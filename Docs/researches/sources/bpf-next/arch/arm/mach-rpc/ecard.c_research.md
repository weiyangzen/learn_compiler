# Research: sources/bpf-next/arch/arm/mach-rpc/ecard.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/ecard.c`
Large expansion-card subsystem: probes slots, allocates resources, runs card loaders via a dedicated kernel thread with custom page tables, exposes an `ecard` bus, handles card IRQ/FIQ dispatch, creates `/proc/bus/ecard/devices`, and exports helper APIs. Dependencies include legacy Acorn memory maps, irqchip chaining, loader assembly stubs, chunk-directory parsing, and resource management; main risks are trusted execution of card-supplied loader code, many custom address-space assumptions, and complex lifetime/locking around the `kecardd` request path.
