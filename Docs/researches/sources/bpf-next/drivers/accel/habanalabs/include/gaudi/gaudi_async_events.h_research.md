# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_events.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_async_events.h`
- Purpose: auto-generated enumeration of Gaudi asynchronous event IDs.
- Important symbols/config: `enum gaudi_async_event_id` starts at explicit hardware IDs and covers PCIe, TPC/MME/DMA/NIC SRAM/HBM ECC, MMU faults, decoder faults, PLLs, SEI, per-engine QMAN/core events, firmware/liveness/reset signals, and status events; terminates with `GAUDI_EVENT_SIZE`.
- Dependencies: none in-file; designed to pair with interrupt decoding and mapping tables.
- Integration role: provides stable symbolic names for firmware/hardware event numbers used in interrupt routing, logging, and fault handling.
- Risks: explicit numbering means insertions/reordering would silently break consumers; sparse numbering shows unused holes, so code must not assume compact ranges except via `GAUDI_EVENT_SIZE`.
- Study notes: event families are grouped by subsystem; QMAN events for all major engines appear late in the table, separate from ECC/decoder faults.
