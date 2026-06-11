# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-novsx.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-novsx.c`
Purpose: FPR regset implementation when VSX is not enabled.

Important symbols/configuration: `fpr_get()`/`fpr_set()` expose 32 FPRs plus `FPSCR`; with real FPU support they copy `thread_fp_state` directly after compile-time layout checks; otherwise reads return zeros from `empty_zero_page` and writes succeed as no-ops.

Dependencies/integration: selected by the Makefile when `CONFIG_VSX != y`; used by `REGSET_FPR` entries in `ptrace-view.c`.

Risks: behavior differs significantly from the VSX build, especially the direct struct copy assumption and dummy zero-page path without FPU regs.

Study notes: the no-VSX path is simpler because FPR state is contiguous and does not share storage with VSX low halves.
