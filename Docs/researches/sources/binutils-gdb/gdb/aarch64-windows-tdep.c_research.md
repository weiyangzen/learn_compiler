# Research: sources/binutils-gdb/gdb/aarch64-windows-tdep.c

Source group: `group-000274-b2938495464f`
Grouped report: `Docs/researches/groups/group-000274-b2938495464f_research.md`

## `sources/binutils-gdb/gdb/aarch64-windows-tdep.c`
- Purpose: Windows OSABI layer for AArch64. It customizes breakpoint encoding and breakpoint-PC semantics on top of the generic AArch64 backend.
- Important symbols:
  - `aarch64_windows_breakpoint[]`: uses `BRK #0xf000`, matching Windows debugger conventions.
  - `aarch64_windows_init_abi`: sets PS register number, overrides software-breakpoint hooks, sets `decr_pc_after_break` to `4`, then calls `windows_init_abi`.
  - `aarch64_windows_osabi_sniffer`: recognizes `pei-aarch64-little` BFD targets as `GDB_OSABI_WINDOWS`.
- Dependencies and integration:
  - Depends on generic AArch64 target code via `aarch64-tdep.h`, plus Windows ABI helpers in `windows-tdep.h`.
  - `INIT_GDB_FILE` registers both the explicit Windows OSABI init function and the COFF sniffer.
- Risks:
  - Breakpoint behavior must stay aligned with the native target’s PC-adjust logic in `aarch64-windows-nat.c`; these files form one semantic unit.
  - The sniffer is narrow and target-string based, so alternate BFD naming would miss Windows ABI selection.
- Study notes:
  - This file is intentionally small: it is the ABI glue layer, while register/context mechanics live in the nat file and architecture-wide logic stays in `aarch64-tdep.c`.
