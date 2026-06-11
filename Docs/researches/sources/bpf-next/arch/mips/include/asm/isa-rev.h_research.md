# Research: sources/bpf-next/arch/mips/include/asm/isa-rev.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/isa-rev.h`
- Purpose: compile-time ISA revision exposure.
- Important symbols/config: `MIPS_ISA_REV` from compiler-defined `__mips_isa_rev`, else `0` for pre-MIPS32/64r1.
- Dependencies/integration/risk: tiny but important input to `cpu-features.h`; risk is confusing build-target ISA with runtime CPU ISA.
