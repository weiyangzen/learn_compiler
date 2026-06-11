# Research: sources/binutils-gdb/gprofng/src/info.h

Source group: `group-000475-77a9df8f4d1b`
Grouped report: `Docs/researches/groups/group-000475-77a9df8f4d1b_research.md`

## `sources/binutils-gdb/gprofng/src/info.h`

Purpose: defines the binary layout for a `.info` section emitted per object file and later aggregated in executables.

Important symbols/configuration:
- `struct info_header`:
  - `endian`, `magic[3]`, `cnt`, `len`, `version`, `phase`, `spare`
- `struct entry_header`:
  - `type`, `len`, `col`, `msgnum`, `line`
- Phase constants:
  - `PHASE_UNKNOWN`, `PHASE_F77`, `PHASE_CC`, `PHASE_CPLUS`, `PHASE_F95`, `PHASE_IROPT`, `PHASE_MAX`
  - `F95_COPYINOUT` special composite value
- Comments specify on-disk ordering, padding to 4-byte multiples, and interpretation of high/low bits for `type` and `msgnum`.

Dependencies/integration:
- Includes `<inttypes.h>` for fixed-width layout.
- This is ABI-relevant source: consumers and producers must agree exactly on field sizes and packing assumptions.
- Integration role is cross-toolchain metadata interchange, not runtime logic.

Risks:
- No explicit packing pragma/attribute; layout depends on normal C struct layout matching the intended serialized format.
- Endianness is described by a field but there is no accessor or conversion helper here.
- `char endian` plus `char magic[3]` is compact, but any reader/writer must preserve exact ordering and 4-byte alignment rules from comments.
- `PHASE_MAX` is `255` while `phase` is `uint16_t`; consumers should not assume only 8-bit storage even though type/msgnum reserve high 8 bits for phase.

Study notes:
- The comments are part of the spec: they define section concatenation semantics, padding, and interpretation of composite fields.
- `type` and `msgnum` both encode “phase in high 8 bits, payload in low 24 bits”, which is the key decoding rule to retain.
