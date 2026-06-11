# Research: sources/bpf-next/arch/arc/include/asm/serial.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/serial.h`
Defines `BASE_BAUD` through `arc_early_base_baud()`, enabling early serial setup to derive baud from DT at runtime. Integration role is earlycon/8250 compatibility for multi-platform kernels.
