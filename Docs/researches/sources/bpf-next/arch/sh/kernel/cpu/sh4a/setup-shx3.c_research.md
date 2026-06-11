# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-shx3.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-shx3.c`
Prototype SH-X3 platform file registering selected SCIFs, two TMUs, interrupt topology, GPIO-based IRQ/IRL pin selection, and NUMA-like bootmem nodes for CPU-local URAM and CSM. The comment explicitly says SCIF2 is intentionally not registered because its INTEVT conflicts with FPU EXPEVT, so the platform avoids supporting that silicon defect. Dependencies include `gpio_request()` for pin muxing, SH INTC descriptors, and bootmem node setup. Risks are prototype-grade hardware quirks, especially the event overlap and duplicated `VIN0`/`VCORE0` vector value `0xb00`.
