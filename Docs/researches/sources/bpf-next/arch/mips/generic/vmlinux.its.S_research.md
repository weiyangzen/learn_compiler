# Research: sources/bpf-next/arch/mips/generic/vmlinux.its.S

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/vmlinux.its.S`
Purpose: generic FIT image skeleton for MIPS kernels. Key symbols/config: defines image `kernel` with load/entry/compression macros and a default config `conf-default`. Integration: board-specific `.its.S` fragments add FDT images/configs on top of this base. Study note: all addresses and compression settings are supplied by preprocessor macros.
