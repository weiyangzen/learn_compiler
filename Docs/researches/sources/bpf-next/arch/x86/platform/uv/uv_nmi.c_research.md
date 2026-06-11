# Research: sources/bpf-next/arch/x86/platform/uv/uv_nmi.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/uv/uv_nmi.c`
Complex UV system-NMI framework supporting hubbed and hubless machines, NMI-source detection, cross-CPU rendezvous, optional pinging of missing CPUs, stack/IP dumps, kdump, KDB/KGDB entry, and health checks. Key configuration is via many module params (`action`, delays, PCH/NMI enable knobs, debug counters); core dependencies are UV MMRs/PCH GPIO MMIO, APIC NMI handlers, kgdb/kexec, and per-CPU/per-node state. Risks are high: busy-wait/atomic state-machine complexity, firmware/platform variance between UV generations, and subtle interactions with perf-generated NMIs.
