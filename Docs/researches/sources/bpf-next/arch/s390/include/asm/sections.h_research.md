# Research: sources/bpf-next/arch/s390/include/asm/sections.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/sections.h`
Adds s390 boot-data section annotations on top of `asm-generic/sections.h`. `__bootdata(var)` and `__bootdata_preserved(var)` place symbols into per-variable subsections that are later merged deterministically, so decompressor/kernel layout identity is a key integration constraint.
