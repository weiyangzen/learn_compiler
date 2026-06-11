# Research: sources/binutils-gdb/sim/common/dv-cfi.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/dv-cfi.h`
- Purpose: constants for the CFI flash model and Intel command set.
- Important symbols/config: standard commands `CFI_CMD_*`, query offsets, Intel command IDs, status-register bits, manufacturer ID.
- Dependencies/integration: shared by `dv-cfi.c`; effectively the device model’s protocol/ABI constants.
- Risks: header only contains Intel-specific command-set support beyond generic CFI basics.
- Study notes: useful lookup table when reading the flash state machine.
