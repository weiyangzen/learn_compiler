# Research: sources/bpf-next/arch/sparc/kernel/fpu_traps.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/fpu_traps.S`
Purpose: SPARC64 floating-point disabled/other trap handling, including lazy FPU restore/save and a `fitos` emulation fast path. Important symbols: `do_fpdis`, `do_fpother_check_fitos`, `do_fptrap`, `TI_FPSAVED`, `TI_FPREGS`, `TI_XFSR`, `TI_GSR`, `FPRS_*`. Dependencies: `etrap`/`rtrap`, thread-info saved FP state, context switching via secondary MMU context, Sun4v MMU patch hooks. Integration role: lazily rehydrates or spills FP state around traps and redirects unsupported/unfinished operations to C or in-assembly emulation. Risks/study notes: correctness depends on FPRS bit interpretation and context switching around `ASI_BLK_S` loads/stores; the `fitos` decode is intentionally narrow and only handles a specific unfinished instruction pattern.
