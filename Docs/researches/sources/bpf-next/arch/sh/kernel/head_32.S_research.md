# Research: sources/bpf-next/arch/sh/kernel/head_32.S

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/head_32.S`
- Purpose: early SH32 boot entry `_stext`; initializes SR/stack/thread-info, optionally reprograms PMB mappings, clears BSS, optionally initializes FDT early, runs `cpu_init`, then jumps to `start_kernel`.
- Integration: exports `boot_params_page` and `stack_start`, which later SMP code reuses for secondary CPU bootstrap. Risk/study: PMB setup is architecture-critical and filled with hard-coded register semantics; misprogramming here breaks the entire virtual-memory model.
