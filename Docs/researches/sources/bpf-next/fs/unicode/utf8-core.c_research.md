# Research: sources/bpf-next/fs/unicode/utf8-core.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/utf8-core.c`
Purpose: Public kernel-facing Unicode normalization/casefold API wrappers, table loading/unloading, hashing helpers, and version parsing.

Important symbols/configuration:
- Validation/comparison:
  - `utf8_validate()`
  - `utf8_strncmp()`
  - `utf8_strncasecmp()`
  - `utf8_strncasecmp_folded()`
- Transformation:
  - `utf8_casefold()`
  - `utf8_normalize()`
  - `utf8_casefold_hash()`
- Table management:
  - `utf8_load(version)` allocates `unicode_map`, requests `utf8_data_table` symbol, verifies version support, selects per-normalization table offsets.
  - `utf8_unload()` drops the symbol reference and frees the map.
- `utf8_parse_version()` parses `major.minor.revision` into `UNICODE_AGE()`.

Dependencies:
- Runtime normalization primitives from `utf8n.h`: `utf8nlen`, `utf8ncursor`, `utf8byte`, version-table structs.
- Kernel module symbol loader: `symbol_request()` / `symbol_put()`.
- Name hashing helpers from `<linux/stringhash.h>`.

Integration role:
- This is the exported API surface used by filesystems and tests; it hides trie/table internals behind `struct unicode_map`.

Risks:
- `utf8_load()` depends on the generated table symbol being available as built-in/module; misconfiguration yields runtime failure.
- Most APIs return `-EINVAL` on malformed UTF-8 or buffer exhaustion, so callers must not conflate invalid data with unequal strings.
- `utf8_casefold()` / `utf8_normalize()` require caller-provided destination sizing.

Study notes:
- This file is thin by design; most algorithmic behavior lives in `utf8-norm.c`.
- The separation between public API and data-table selection is clear here: load once, then reuse `unicode_map` for all operations.
