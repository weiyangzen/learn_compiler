# Research: sources/bpf-next/drivers/gpio/gpio-ixp4xx.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ixp4xx.c`
- Purpose: Intel IXP4xx SoC GPIO driver with irqdomain hierarchy and optional clock-output configuration on GPIO 14/15.
- Important symbols/configuration: generic-chip config uses `GPOUT`, `GPOE`, `GPIN`; interrupt style is programmed through 3-bit fields in `GPIT1/2`; `irq_edge` bitmap tracks which lines are edge-triggered so unmask can ACK level IRQs only; `child_to_parent_hwirq()` maps GPIO child lines to CPU IRQs.
- Dependencies/integration: OF platform driver (`intel,ixp4xx-gpio`); depends on parent IRQ domain lookup from DT; uses raw read/write due to endianness peculiarities and sets `GPIO_GENERIC_BIG_ENDIAN_BYTE_ORDER` only on big-endian kernels.
- Risks/study notes: only GPIO lines 0..12 are mapped to parent IRQs; chip base is hard-coded to 0 for legacy compatibility; device-tree booleans for clock outputs can repurpose GPIO 14/15 away from GPIO use.
