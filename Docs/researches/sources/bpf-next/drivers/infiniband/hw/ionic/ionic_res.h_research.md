# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_res.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_res.h`
- Purpose: lightweight resource-ID allocation helpers and queue-id/bit-index remapping utilities.
- Important symbols: `ionic_resid_bits` wraps Linux `ida`; `ionic_resid_get[_shared]()` and `ionic_resid_put()` allocate/free IDs; `ionic_bitid_to_qid()` and `ionic_qid_to_bitid()` rearrange queue-group and UDMA bits.
- Integration role: used by device/resource creation paths to allocate PD/AH/MR/QP/CQ/DB IDs and to map between an allocation bitmap layout and firmware queue IDs with UDMA partitioning.
- Design notes: the big block comment on `bitid <-> qid` is important; it explains how even/odd queue groups are split across the two UDMAs while still enabling contiguous allocation scans per UDMA.
- Risks: these transforms assume stable `qgrp_shift` and `half_qid_shift` conventions; off-by-one mistakes here would misroute queues to the wrong hardware lane rather than just fail obviously.
- Study notes: keep this mapping in mind when reading any control-path code that assigns `qpid`, `cqid`, or `udma_idx`.
