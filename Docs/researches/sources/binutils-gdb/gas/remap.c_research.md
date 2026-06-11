# Research: sources/binutils-gdb/gas/remap.c

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/remap.c`
- Purpose: implements `-fdebug-prefix-map` support for debug-path rewriting.
- Data model: singly linked `debug_prefix_map` list storing old/new prefixes plus cached lengths.
- Key functions: `add_debug_prefix_map` parses `OLD=NEW`, fatal-errors on malformed input, and prepends a new mapping; `remap_debug_filename` applies the first matching prefix using `filename_ncmp` and returns newly allocated rewritten or original path.
- Dependencies/integration: uses GAS allocation/error helpers and `filenames.h` path-prefix comparison; intended for debug info emission paths that want reproducible or remapped source names.
- Risks/study notes: mappings are prepended, so later options take precedence. No normalization is done here; behavior depends on exact prefix matching semantics in `filename_ncmp`.
