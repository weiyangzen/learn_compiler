# Research: sources/binutils-gdb/gdb/std-regs.c

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/std-regs.c`
- Purpose: installs fallback built-in user registers `$fp`, `$pc`, `$sp`, and `$ps` when the target does not provide its own aliases.
- Important symbols: `value_of_builtin_frame_fp_reg`, `value_of_builtin_frame_pc_reg`, `value_of_builtin_frame_sp_reg`, `value_of_builtin_frame_ps_reg`, and `INIT_GDB_FILE(frame_reg)`.
- Dependencies: frame APIs, `user-regs.h`, value allocation/helpers, and gdbarch register-number/address conversion hooks.
- Integration role: provides portable debugger-visible convenience registers backed by frame state rather than necessarily raw architectural registers.
- Risks: behavior differs by target: `$fp` and `$pc` may come from raw registers when available, otherwise from frame-derived addresses/PCs; `$sp` and `$ps` error out if the architecture does not expose corresponding regnums.
- Study notes: the `$fp` path preserves an old compatibility hook via `gdbarch_deprecated_fp_regnum`; the comments explain why this is legacy behavior.
