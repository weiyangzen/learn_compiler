# Research: sources/bpf-next/drivers/pcmcia/Kconfig

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/Kconfig`
Purpose: Kconfig menu for PCMCIA/CardBus subsystem and socket-driver selection. Important configuration: top-level `PCCARD`, `PCMCIA` for 16-bit support, `CARDBUS`, and bridge/socket options such as `YENTA`, `PD6729`, `PCMCIA_BCM63XX`, `PCMCIA_SA1100`, `OMAP_CF`, `ELECTRA_CF`; helper booleans include `PCMCIA_LOAD_CIS`, `PCCARD_NONSTATIC`, `PCMCIA_PROBE`, and `PCMCIA_DEBUG`. Dependencies: ties features to architecture/platform symbols (`PCI`, `ARM`, `MIPS_DB1XXX`, `PPC_PASEMI`, etc.) and selects support libraries like `CRC32`, `FW_LOADER`, `PCMCIA_SOC_COMMON`. Integration role: controls which core objects and platform socket drivers are built, and whether runtime features like userspace CIS overrides or IRQ probing exist. Risks/study notes: many options default to `y`, so build coverage is broad; `PCMCIA_PROBE` affects IRQ allocation strategy in the core; `PCCARD_NONSTATIC` changes resource-manager composition.
