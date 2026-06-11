# Research: sources/bpf-next/arch/xtensa/kernel/s32c1i_selftest.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/s32c1i_selftest.c`
Purpose: early self-test for `S32C1I` atomic compare-and-swap. Key symbols: `probed_compare_swap`, temporary exception handler `do_probed_exception`, `check_s32c1i` early_initcall. Dependencies: trap handler replacement and `scompare1`. Integration role: validates atomic primitive availability/behavior at boot, or warns when hardware lacks it. Risks/study notes: any exception during probe currently panics because such exceptions are unsupported for deployed SMP-safe atomic semantics.
