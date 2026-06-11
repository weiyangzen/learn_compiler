# Research: sources/binutils-gdb/gdb/cris-tdep.h

Source group: `group-000294-fb11f7054b9a`
Grouped report: `Docs/researches/groups/group-000294-fb11f7054b9a_research.md`

## `sources/binutils-gdb/gdb/cris-tdep.h`
Purpose: tiny CRIS target-dependent `gdbarch` state carrier.

Important symbols/configuration:
- `struct cris_gdbarch_tdep`: stores `cris_version`, `cris_mode`, and `cris_dwarf2_cfi`.

Dependencies/integration:
- Included by `cris-tdep.c`; instances are allocated in `cris_gdbarch_init` and read everywhere via `gdbarch_tdep<cris_gdbarch_tdep>`.

Risks:
- Minimal state means most behavior is driven indirectly by globals/user settings at arch construction time, not by richer runtime validation.

Study notes:
- This header is the contract for per-architecture CRIS state; all interesting behavior lives in the `.c` file.
