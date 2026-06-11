# Research: sources/bpf-next/drivers/net/ethernet/alacritech/slic.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/alacritech/slic.h`
- Private header for the Alacritech SLICOSS driver: device IDs, register offsets, status/error bit definitions, firmware names, EEPROM layouts, queue sizes, stats helpers, and main driver structs.
- Important symbols: SLIC register map (`SLIC_REG_*`), IRQ/status bits (`SLIC_ISR_*`), firmware constants, `SLIC_INC_STATS_COUNTER` / `SLIC_GET_STATS_COUNTER`, EEPROM structs for Mojave/Oasis, queue/data structures, and `struct slic_device`.
- Dependencies: PCI, DMA mapping, netdevice, lists, `u64_stats_sync`, and standard Linux type headers.
- Integration role: shared contract between the main driver and hardware; it defines both MMIO accessors and all driver-owned queue/state objects used in `slicoss.c`.
- Risks/study notes: queue lengths are power-of-two by design; EEPROM structs encode on-card layout directly and must match hardware/firmware; the stats macros imply lockless readers and serialized writers.
