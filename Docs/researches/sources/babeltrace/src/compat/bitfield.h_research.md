# Research: sources/babeltrace/src/compat/bitfield.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/compat/bitfield.h`
- Purpose: portable macro framework to read/write arbitrary-width bitfields at arbitrary bit offsets with explicit endianness handling.
- Important symbols/configuration: low-level shift/mask helpers (`_bt_*`), compile-time assertions, native/le/be read-write macros (`bt_bitfield_write*`, `bt_bitfield_read*`), and two’s-complement enforcement.
- Dependencies/integration: depends on `compat/limits.h` and `compat/endian.h`; this is binary-layout tooling for trace packet/event parsing and serialization.
- Risks: macro-heavy API has strict preconditions on widths/types, uses GNU `__typeof__`, and can be hard to debug; correctness depends on caller choosing a backing `type` large enough and a destination/source object with sufficient width.
- Study notes: the code explicitly emulates safe signed right-shift semantics if the compiler does not sign-extend.
