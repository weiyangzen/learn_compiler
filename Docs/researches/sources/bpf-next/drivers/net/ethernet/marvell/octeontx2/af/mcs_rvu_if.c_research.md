# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_rvu_if.c

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mcs_rvu_if.c`

- Purpose: RVU/AF control-plane bridge for MCS. It wires mailbox messages to the core MCS helpers, manages PF/VF interrupt notification delivery, and performs RVU-side initialization and teardown.
- Important symbols/configuration: the `M(...)` macro and `MBOX_UP_MCS_MESSAGES` generate AF->PF mailbox allocation helpers. `rvu_mbox_handler_mcs_*` functions expose per-feature operations: stats, resource alloc/free, FlowID programming, SA/SecY/SC programming, port config, LMAC mode, PN thresholds, and control-packet rules. `mcs_add_intr_wq_entry()` filters hardware events against PF/VF `intr_mask`, queues them on `rvu->mcs_intrq_head`, and schedules `mcs_intr_handler_task()` to send mailbox notifications.
- Dependencies: `mcs.h`, `mcs_reg.h`, `rvu.h`, `lmac_common.h`, and the AF mailbox/workqueue infrastructure (`otx2_mbox_*`, `queue_work`, locks in `struct rvu`).
- Integration role: this file is the software API layer seen by PF/VF control paths. It serializes resource changes with `rvu->rsrc_lock`, serializes stats access with `mcs->stats_lock`, and translates hardware events into mailbox notifications.
- Risks: `rvu_mcs_set_lmac_bmap()` uses an uninitialized local `lmac_bmap` before `set_bit()`, so the computed active-port bitmap can contain garbage bits. `rvu_mbox_handler_mcs_alloc_resources()` returns `0` even if allocation failed (`rsrc_id < 0`), only logging the error; callers must inspect the response carefully and may miss failures. Like the core allocator, multi-resource allocation paths do not roll back partial success.
- Study notes: CNF10K-B-specific stats handlers explicitly call `mcs_set_force_clk_en()` before/after reads, showing that the RVU layer is aware of variant quirks. `rvu_mcs_init()` also installs the default bypass FlowID entry and sets all visible LMACs to operational mode after the PCI drivers have probed.
