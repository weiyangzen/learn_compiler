# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_regs.h`
Purpose: full auto-generated MMIO map for NIC0 queue manager (`QMAN`), covering producer queues, completion queues, command processor, arbitration, and status.

Important symbols/configuration: major groups are `GLBL_*` global control/error registers; `PQ_*` producer queue base/size/index/config; `CQ_*` completion queue config/status/pointers; `CP_*` command-processor message/fence/status/predicate/debug registers; `PQC_*` queue-cache configuration; `ARB_*` arbitration weights/credits/choices; `ARC_CQ_*` ARC-facing CQ; and low-level diagnostics/perf/rate-limit registers near the end.

Dependencies: this address map is complemented by `nic0_qm0_cgm_regs.h` for clock gating and `nic0_qm_arc_aux0_regs.h` for embedded ARC auxiliary control. `gaudi2_regs.h` later derives generic QM offsets from analogous PDMA blocks, not from this file directly.

Integration role: programs NIC-side work submission/completion plumbing. It is the core register surface for queue setup, doorbell/message routing, completion tracking, and arbitration within the NIC QM pipeline.

Risks: very dense, repeated register patterns invite off-by-one queue selection bugs. There are multiple queue domains (`PQ`, `CQ`, `ARC_CQ`, `PQC`) and message bases/fence counters per queue index, so code must keep index-space conventions straight. No field masks are included here.

Study notes: group the map mentally by pipeline stage: global config, producer queues, completion queues, CP messaging/fences, arbitration, ARC CQ, then diagnostics. The suffix `_0.._4` indicates per-CQ/CP slots; `_0.._3` often indicates four producer queues.
