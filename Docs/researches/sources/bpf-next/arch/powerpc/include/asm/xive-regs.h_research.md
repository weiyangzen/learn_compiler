# Research: sources/bpf-next/arch/powerpc/include/asm/xive-regs.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/xive-regs.h`
Purpose: register/bitfield catalog for XIVE ESB state machine MMIO and Thread Management (TM/TIMA) register layout. Dependencies/integration: hardware ABI header consumed by XIVE drivers/KVM; risk/study note: comments here are unusually valuable because they document ESB PQ-state semantics and special side-effecting loads/stores, which are not obvious from offsets alone.
