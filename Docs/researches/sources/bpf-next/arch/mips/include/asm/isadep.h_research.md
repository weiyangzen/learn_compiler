# Research: sources/bpf-next/arch/mips/include/asm/isadep.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/isadep.h`
- Purpose: exposes ISA-family-dependent constants for privilege bit encoding in CP0 status.
- Important symbols/config: `KU_MASK`, `KU_USER`, `KU_KERN`, with different values for `CONFIG_CPU_R3000` versus later CPUs.
- Dependencies/integration/risk: small compatibility shim for code touching old/new status layouts; misuse across CPU families would break mode checks.
