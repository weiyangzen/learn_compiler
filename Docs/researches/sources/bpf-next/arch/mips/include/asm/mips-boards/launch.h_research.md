# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/launch.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/launch.h`
Purpose: CPU secondary-launch mailbox format for MIPS boards. It defines `struct cpulaunch`, assembler offsets, flag bits (`LAUNCH_FREADY/FGO/FGONE`), mailbox base/count, and the polling period constant; there are no heavy dependencies. Integration is SMP bring-up protocol between boot CPU and secondaries; study note: the struct padding comment shows cache-line placement is part of the ABI.
