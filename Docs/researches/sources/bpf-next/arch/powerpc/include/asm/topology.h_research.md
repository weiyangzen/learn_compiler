# Research: sources/bpf-next/arch/powerpc/include/asm/topology.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/topology.h`
Purpose: exposes NUMA/topology helpers for CPU-to-node, bus-to-node, sibling/core/die masks, and SMT online/primary-thread policy. Dependencies/integration: heavily config-gated by `CONFIG_NUMA`, `CONFIG_PPC_SPLPAR`, `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_HOTPLUG_SMT`; risk/study note: many APIs collapse to stubs without NUMA/SMP, so call sites must tolerate no-op behavior and node-0 fallback in early boot.
