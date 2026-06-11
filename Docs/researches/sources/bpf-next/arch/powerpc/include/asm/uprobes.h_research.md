# Research: sources/bpf-next/arch/powerpc/include/asm/uprobes.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/uprobes.h`
Purpose: defines PowerPC-specific uprobe opcode type, software-breakpoint constants, and per-probe/per-task arch storage. Dependencies/integration: tied to `<asm/probes.h>` and breakpoint instruction encoding; risk/study note: `MAX_UINSN_BYTES` is only 8, reflecting the maximum instruction sequence moved to XOL for PPC uprobes.
