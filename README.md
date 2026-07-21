# obsidian-lab

A monorepo of the customizations I use to shape my [Obsidian.md](https://obsidian.md)
setup.

## What's inside

| Part               | What it is                                                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| plugin-scripts     | TypeScript user scripts for the Templater and QuickAdd plugins.                                                                                        |
| css-snippets       | CSS snippets that tweak Obsidian's appearance.                                                                                                         |
| raycast-scripts    | Raycast script commands (Bash) for driving Obsidian from outside the app.                                                                              |
| web-clipper        | Templates for the Obsidian Web Clipper, authored in PKL.                                                                                               |
| properties-schemas | JSON Schemas describing my notes' frontmatter — the contract that `gembu` validates against.                                                           |
| gembu              | A Rust CLI that validates Markdown YAML frontmatter against JSON Schema, meant to run as a pre-commit hook over a vault. See `crates/gembu/README.md`. |

## How it's built

A Bun workspace (`packages/`) and a Cargo workspace (`crates/`), tied together
by a Nix flake that redistributes each part's committed `dist/` as
`packages.<name>`.

## License

[MIT](LICENSE) © tkoyasak
