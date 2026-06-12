# Research: sources/gcc/gcc/regenerate-attr-urls.py

## Purpose
`regenerate-attr-urls.py` regenerates `gcc/attr-urls.def` by parsing generated GCC HTML documentation and extracting attribute index anchors. It turns documentation anchors into a compact C definition file mapping attribute names to URL suffixes.

## Important APIs/Data Structures
- `Index`: central parser/accumulator class.
  - `entries`: flat list of parsed tuples `(url_suffix, name, kind, extra_text)`.
  - `entries_by_kind`: grouped output map keyed by attribute kind; in current logic every accepted entry is stored under `"all"`.
- Parsing/generation methods:
  - `add_entry`
  - `parse_attribute_index`
  - `parse_html_line_attribute_index`
  - `generate_file`
  - `write_file`
- Constants and CLI:
  - `INDEX_REL_PATH = 'gcc/Attribute-Index.html'`
  - `main(args)`
  - `--unit-test` mode
- Embedded `unittest` coverage in `TestParsingIndex`.

## Control Flow
In normal mode, `main` constructs an `Index`, parses `base_html_dir / gcc/Attribute-Index.html`, and writes the generated definitions to `src_gcc_dir / gcc / attr-urls.def`. Parsing is line-oriented: `parse_attribute_index` streams the HTML file line by line and hands each line to `parse_html_line_attribute_index`.

`parse_html_line_attribute_index` first normalizes preprocessed GCC website escape sequences such as `_002d` and `_002a`, then applies a regex that expects an anchor containing a `<code>` element. If the line matches, it extracts `url_suffix`, attribute `name`, and trailing descriptive text. It strips a leading `", "` from the extra text, rejects names containing `(`, and records the result as an `"all"` attribute entry.

`write_file` emits a generated C source fragment: one `const attr_url_entry ...[]` array per kind, followed by a static table describing each array and its size. In unit-test mode, the script treats `base_html_dir` as test input root, sets `INPUT_HTML_PATH`, and executes the embedded tests instead of generating output.

## Dependencies
- Standard Python libraries only: `argparse`, `pathlib`, `sys`, `re`, `unittest`, plus `json`, `os`, and `pprint` imports that are not central to the current logic.
- Input contract depends on HTML produced by GCC's `make html` pipeline and its preprocessing conventions.
- Output contract depends on GCC source-tree layout containing `gcc/attr-urls.def`.

## Integration Points
- Consumes generated documentation rather than compiler sources directly, so it bridges the docs build and backend source tree.
- Produces `attr-urls.def`, which is intended for C/C++ compilation inside GCC and therefore must match expected table syntax and `attr_url_entry` layout.
- The script is meant to be run from a GCC build tree with both built HTML and source tree paths available, as described in its usage banner.

## Risks
- Parsing is regex- and line-based, so small HTML formatting changes can silently drop entries.
- The script intentionally rejects names containing parentheses, meaning certain documented attributes remain unlinked by design.
- It assumes the current docs preprocessing escape scheme (`_002d`, `_002a`); changes there require manual script updates.
- Output grouping is hardcoded to `"all"` even though the structure still supports kinds, so future doc format shifts could expose stale assumptions.

## Test/Build Signals
- `--unit-test` runs embedded `unittest` cases that cover representative parsing scenarios and a real-file smoke test against `Attribute-Index.html`.
- Successful normal execution should rewrite `gcc/attr-urls.def` without exceptions.
- Build-level validation comes from downstream compilation of the generated `.def` file and from diffing regenerated output when docs change.

