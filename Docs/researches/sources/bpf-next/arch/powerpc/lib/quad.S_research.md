# Research: sources/bpf-next/arch/powerpc/lib/quad.S

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/lib/quad.S`
Tiny assembly helpers for 128-bit load/store and reservation variants used by instruction emulation. Exports `do_lq`, `do_stq`, `do_lqarx`, and `do_stqcx`, each wrapped with `EX_TABLE` fixups to return `-EFAULT` instead of taking a fault. Integration is through `sstep.c`; study the register ABI carefully because results/CR state are returned through fixed registers and memory pointers.
