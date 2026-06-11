# Research: sources/bpf-next/arch/mips/math-emu/dsemul.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/dsemul.c`
- Purpose: delay-slot emulation by copying one user instruction plus a synthetic `BREAK_MATH()` trap into a per-process user page at `STACK_TOP`, then jumping user EPC there instead of fully interpreting arbitrary MIPS instructions.
- Important symbols: `struct emuframe`, `dsemul_page()`, `alloc_emuframe()`, `free_emuframe()`, `mips_dsemul()`, `dsemul_thread_cleanup()`, `dsemul_thread_rollback()`, `do_dsemulret()`. Per-mm state lives in `mm->context.bd_emupage_*`; per-thread state lives in `thread.bd_emu_*`.
- Dependencies/integration: relies on `access_process_vm()` to write user memory, MIPS ISA16/microMIPS helpers, `BREAK_MATH`, and FPU emulator stats via `MIPS_FPU_EMU_INC_STATS`. Cleanup hooks are split across thread, mm, and trap-return paths.
- Risks: user-controlled execution inside the emulation page means cleanup must tolerate fake `BRK_MEMU`, branches into the page, signals, and instruction-generated traps. Allocation waits on a shared bitmap and signal interruption returns `SIGBUS`. `within_emuframe()` trusts EPC range only, so correctness depends on matching thread frame bookkeeping.
- Study notes: this file is mostly lifecycle/state-management glue, not arithmetic emulation.
