# Research: sources/binutils-gdb/gdb/source-cache.c

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/source-cache.c`

- Purpose: caches source file contents and optional syntax-highlighted output for source display commands.
- Important symbols/configuration:
  - Global `g_source_cache`.
  - `MAX_ENTRIES` = 5 for the styled/plain text cache; offset cache is unbounded.
  - `use_gnu_source_highlight`: maintenance-controlled toggle for GNU Source Highlight integration.
  - `source_cache::get_plain_source_lines`: reads source file, warns if newer than executable, populates line-offset cache.
  - `try_source_highlight`: uses GNU Source Highlight, or falls back to `ext_lang_colorize`.
  - `source_cache::ensure`: cache lookup/refill, simple LRU-like behavior, remembers files where styling failed.
  - `extract_lines`, `get_source_lines`, `get_line_charpos`: line-slicing and offset retrieval.
  - Commands/tests: `maint flush source-cache`, `maint set/show gnu-source-highlight enabled`, selftests for extraction/highlighting.
- Dependencies:
  - Source file opening via `open_source_file`, symtabs/objfiles/exec mtime data.
  - Optional `srchilite` library and GDB style/output settings.
  - `ext_lang_colorize` fallback from source/colorization infrastructure.
- Integration role:
  - Shared cache used by source-display features to avoid repeated disk reads and repeated highlighting work.
  - Hooks into maintenance command tree and selftest registration.
- Risks:
  - Cache is intentionally small for contents but offset cache is not size-limited.
  - `ensure` uses vector swapping for recency but is “not strictly LRU”.
  - Styling failure is memoized per file until cache flush; environment/tooling changes won’t retry automatically.
  - Reads whole files into memory; large sources could be expensive.
- Study notes:
  - The code cleanly separates plain-text loading from optional styling.
  - The newline handling is deliberate so final newlines display correctly and line-offset semantics stay stable.
