# Research: sources/bpf-next/arch/sparc/include/asm/smp_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/smp_64.h`
Purpose: sparc64 SMP declarations for sibling/core topology, IPIs, CPU death/hotplug, and global register/PMU capture. It depends on percpu, bitops, cacheline, `starfire.h`, and `spitfire.h`; important exported objects include per-CPU `cpu_sibling_map` and `cpu_core_map`. Integration is with scheduler topology, xcalls, stop/release, and diagnostics; risk is mostly around config-gated hotplug paths and platform-specific CPU ID behavior.
