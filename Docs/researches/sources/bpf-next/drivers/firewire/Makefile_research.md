# Research: sources/bpf-next/drivers/firewire/Makefile

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/Makefile`
- Purpose: maps Kconfig selections to FireWire core and feature object composition.
- Important symbols/configuration: `firewire-core-y` aggregates `core-trace.o`, `core-card.o`, `core-cdev.o`, `core-device.o`, `core-iso.o`, `core-topology.o`, `core-transaction.o`; controller/protocol modules are single-object aggregations (`ohci.o`, `sbp2.o`, `net.o`).
- Dependencies: directly tied to `CONFIG_FIREWIRE*` symbols from `Kconfig`, including KUnit test object emission.
- Integration role: shows the real internal layering: tracing is part of core, and `device-attribute-test.c` is not listed because it is textually included by `core-device.c`.
- Risks: ordering inside `firewire-core-y` matters for whole-object linkage visibility only minimally, but inclusion of `core-trace.o` confirms tracepoint definitions live in the core module rather than controller code.
- Study notes: `CONFIG_PROVIDE_OHCI1394_DMA_INIT` adds `init_ohci1394_dma.o`, indicating optional compatibility/bootstrap support outside the main `FIREWIRE_OHCI` switch.
