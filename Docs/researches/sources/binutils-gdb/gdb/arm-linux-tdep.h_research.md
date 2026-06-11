# Research: sources/binutils-gdb/gdb/arm-linux-tdep.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-linux-tdep.h`
- Purpose: shared ARM/Linux register-format constants and helper declarations, especially for NWFPE/FPA emulation.
- Important symbols: `ARM_LINUX_SIZEOF_NWFPE`, `NWFPE_*_OFFSET`, the `arm_linux_supply/collect_*` declarations, and Linux ARM `HWCAP_*` values.
- Dependencies/integration: consumed by both native register-transfer code and target-dependent regset/corefile code.
- Risks/study notes: the NWFPE layout comments explain why register conversion code has to respect per-register tags. These constants are low-level ABI definitions; incorrect offsets would silently corrupt FP register interpretation.
