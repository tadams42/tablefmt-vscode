# Changelog

## [0.3.3]

- Docs: README shows VS Code Marketplace and Open VSX badges
- Build: the release workflow can be re-run by hand; it skips versions that
  are already published

## [0.3.2]

- Build: releases publish to the VS Code Marketplace and Open VSX via
  trusted publishing (OIDC) instead of a personal access token

## [0.3.1]

- Fix: `Data to table` honours CSV quoting — a `"..."` field may contain the
  delimiter (and newlines), `""` is a literal quote; delimiter detection ignores
  quoted text
- Fix: a `|` inside a cell is escaped in pipe-separated output (`\|`, or
  `\vert{}` for org-mode) and read back as a literal pipe, so it no longer
  splits the cell

## [0.3.0]

- Fix: blank cells no longer collapse — `|  | c2 | c3 |` keeps its empty first
  column instead of silently dropping it
- Fix: the `github` (markdown) delimiter row is now padded like a content row
  (`| --- | --- |` instead of `|-----|-----|`)
- Fix: markdown alignment markers (`:--`, `--:`, `:-:`) are parsed and preserved;
  the declared alignment overrides numeric detection when padding cells, and
  carries over to the other output styles (including AsciiDoc `^` for centred)
- Numeric columns now get a `---:` marker in the markdown delimiter row, so a
  rendered preview is right-aligned to match the raw text
- Column add/remove now shifts the per-column alignments along with the cells
- Fix: indentation is now taken as the *common* leading whitespace rather than
  the deepest. The borderless styles (`psql`, `rst`) pad their first column with
  a space, which was read as indentation, so each reformat pushed the table one
  column further right. Right-aligned RST cells were also mis-sliced and could
  lose leading characters
- Fix: `Format table to style` parsed the source with the *target* style, so
  converting a pipe table to `rst` failed with "RST table requires at least 2
  separator lines" and other cross-grammar conversions misread the source. All
  12 styles now convert to and from each other

## [0.2.2]

- cleanup, automation

## [0.2.1]

- Improve VS Code Marketplace visibility: better display name, description, and keywords
- Add extension icon (Fluent UI `table_simple`, white on blue)
- Add dark gallery banner

## [0.2.0]

Complete rewrite — no external binary required.

- Drop dependency on the `tablefmt` CLI binary; all table logic is now implemented in TypeScript
- New command set (replaces the previous 9 commands):
  - `tablefmt: Data to table` — auto-detect delimiter, format with default style
  - `tablefmt: Data to table with style` — prompt for style first, then format
  - `tablefmt: Format table` — detect existing table style, re-align columns in place
  - `tablefmt: Format table to style` — re-render table in a chosen style
  - `tablefmt: Add column before cursor`
  - `tablefmt: Add column after cursor`
  - `tablefmt: Remove column at cursor`
- All format/prettify commands work both on a selection and without one (auto-finds table bounds around cursor)
- Numeric columns are right-aligned automatically
- Tables inside code comments (`//`, `#`, `*`, `///`) are supported — prefixes are stripped before formatting and restored after
- Remove `tablefmt.executablePath` setting (no longer needed)
- Add Vitest unit test suite (131 tests, golden output verified against the Rust binary)

## [0.1.1]

- Fix publisher info in marketplace URLs

## [0.1.0]

- Initial release
- `tablefmt: Format selection as table` command
- `tablefmt: Prettify selected table (re-align columns)` command
- `tablefmt.executablePath` and `tablefmt.defaultStyle` settings
- Context menu entries when text is selected
