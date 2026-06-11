# Research: sources/bpf-next/arch/powerpc/include/asm/ultravisor-api.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ultravisor-api.h`
Purpose: defines Ultravisor return-code aliases and opcode numbers for secure-VM management calls. Dependencies/integration: reuses hypervisor return codes from `<asm/hvcall.h>`; risk/study note: these numeric opcodes are external firmware ABI and should be treated as stable contract values.
