# Research: sources/bpf-next/arch/mips/math-emu/me-debugfs.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/me-debugfs.c`
- Purpose: exposes per-CPU FPU emulator counters through debugfs and provides a local-CPU clear interface.
- Important symbols: `DEFINE_PER_CPU(fpuemustats)`, `fpuemu_stat_get()`, `adjust_instruction_counter_name()`, `fpuemustats_clear_show()`, `debugfs_fpuemu()`.
- Dependencies/integration: depends on `struct mips_fpu_emulator_stats` layout from `<asm/fpu_emulator.h>`; uses field offsets as opaque `void *` file-private data.
- Risks: `fpuemustats_clear_show()` clears only the current CPU’s counters, while reads sum online CPUs, so “clear” is not global. Large duplicated field lists are maintenance-heavy and must track struct changes exactly.
- Study notes: instruction debugfs names intentionally translate `_` to `.` to resemble real MIPS mnemonics.
