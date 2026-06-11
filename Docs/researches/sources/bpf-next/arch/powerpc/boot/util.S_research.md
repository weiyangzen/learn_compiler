# Research: sources/bpf-next/arch/powerpc/boot/util.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/util.S`
Purpose: miscellaneous low-level helpers, currently `udelay` and `timebase_period_ns`. Key symbols: global `timebase_period_ns` defaulting to 60 ns, `udelay` using `TBR` reads. Dependencies: timer SPR helpers/macros from `ppc_asm.h`. Role: software delay primitive used by serial editing, PCI reset timing, and other early boot waits. Risks/study: delay accuracy depends on `timebase_period_ns` being updated correctly by platform code.
