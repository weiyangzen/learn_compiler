# Research: sources/bpf-next/drivers/misc/pvpanic/Kconfig

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/pvpanic/Kconfig`
- Purpose: Kconfig for the pvpanic core and transport drivers.
- Important symbols: `PVPANIC`, `PVPANIC_MMIO`, `PVPANIC_PCI`.
- Dependencies: `HAS_IOMEM`, `ACPI || OF`, and `PCI`.
- Integration role: splits common pvpanic logic from MMIO and PCI frontends.
- Risks: none in code; note `PVPANIC` itself is `bool`, so transports depend on it rather than selecting it.
- Study notes: `PVPANIC_MMIO` and `PVPANIC_PCI` both build the shared `pvpanic.o`.
