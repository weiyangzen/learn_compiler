# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_ids_map_extended.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2_async_ids_map_extended.h`
- Purpose: auto-generated lookup table from fabric-controller event IDs (`fc_id`) to CPU-visible interrupt/message IDs plus handling policy.
- Important symbols: `enum event_reset_type` classifies fallout as `NONE`, `COMPUTE`, or `HARD`; `struct gaudi2_async_events_ids_map` carries `fc_id`, `cpu_id`, `valid`, `msg`, `reset`, and a 64-byte event name.
- Table shape: `gaudi2_irq_map_table[]` is a dense array indexed by `fc_id`; many early and trailing slots are placeholders with `valid = 0` and empty names, while valid entries cover PCIe, TPC/MME/EDMA/KDMA/PDMA ECC, HBM/HMMU/HIF/NIC/SM/XBAR faults, BMON/SPMU signals, VM alarms, queue-manager events, and firmware-originated messages.
- Integration role: consumers can classify events by severity and transport. `msg = 1` entries appear to represent firmware/queue-manager style notifications, while many hardware fault entries keep `msg = 0`.
- Dependencies: standalone except for normal C types; intended to be consumed by Gaudi2 interrupt/event handling code elsewhere.
- Risks: the table is `static` in a header, so every including translation unit gets its own full copy; many different `fc_id` values share the same `cpu_id`, so consumers must treat `cpu_id` as a multiplexed destination rather than a unique key; correctness depends entirely on generator output.
