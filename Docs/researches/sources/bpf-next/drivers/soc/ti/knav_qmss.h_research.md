# Research: sources/bpf-next/drivers/soc/ti/knav_qmss.h

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/knav_qmss.h`
- Purpose: internal header for Keystone QMSS, defining register layouts, range/pool/queue/PDSP data structures, constants, and internal helpers.
- Important symbols: `struct knav_device`, `struct knav_queue_inst`, `struct knav_queue`, `struct knav_range_info`, `struct knav_acc_info`, `struct knav_pdsp_info`, `struct knav_range_ops`, `knav_find_pdsp()`.
- Dependencies/integration: shared by QMSS queue management and accumulator code; references public types from `linux/soc/ti/knav_qmss.h` and exposes `knav_init_acc_range()` / `knav_queue_notify()`.
- Risks: many structures embed mutable lifetime/state fields that must stay consistent across queue, pool, IRQ, and accumulator code; there is no encapsulation boundary here.
- Study notes: the header shows the overall model clearly: QMSS is split into queue managers, descriptor regions/pools, queue ranges, optional accumulator backing, and optional PDSP firmware control.
