# Research: sources/bpf-next/fs/unicode/utf8n.h

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/utf8n.h`
Purpose: Shared internal header for the Unicode normalization runtime and generated data table.

Important symbols/configuration:
- API declarations:
  - `utf8version_is_supported()`
  - `utf8nlen()`
  - `utf8ncursor()`
  - `utf8byte()`
- `struct utf8cursor` carries streaming normalization state, including scan restart state and a small Hangul scratch leaf buffer.
- Table ABI:
  - `struct utf8data { maxage, offset }`
  - `struct utf8data_table` with age table, per-normalization table arrays, and raw trie blob.
- `extern const struct utf8data_table utf8_data_table;` is the generated symbol loaded by `utf8-core.c`.

Dependencies:
- `<linux/unicode.h>` for `struct unicode_map` and `enum utf8_normalization`.
- Shared by `utf8-core.c`, `utf8-norm.c`, generated `utf8data.c`, and tests.

Integration role:
- Defines the contract between generated data, runtime engine, and public API layer.

Risks:
- This header is effectively an ABI between generator output and runtime consumer; field order and semantics must stay aligned.
- Cursor fields are intentionally low-level; external misuse would be easy, though the file is internal-oriented.

Study notes:
- If studying the Unicode subsystem, this header is the compact map of the runtime architecture: one loaded table, two normalization modes, one streaming cursor API.
