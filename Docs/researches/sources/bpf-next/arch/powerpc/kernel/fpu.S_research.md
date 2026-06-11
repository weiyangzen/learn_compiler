# Research: sources/bpf-next/arch/powerpc/kernel/fpu.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/fpu.S`
Purpose: low-level FP/VSX save-restore and lazy-FPU enable paths used by exception handling and task switching. Important symbols are `load_fp_state`, `store_fp_state`, `load_up_fpu`, and `save_fpu`; `CONFIG_VSX` switches the save/restore macros between FPR-only and VSR-aware sequences via feature fixups. Dependencies/integration: thread offsets from `asm-offsets.h`, MSR FP/VSX bits, PACA/current-thread state, and exception return conventions; risk centers on exact register clobber assumptions, 32-bit vs 64-bit return-frame handling, and the requirement that callers have already enabled FP state when using the pure load/store helpers.
