# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr_roce_cm.c

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr_roce_cm.c`
- **Purpose:** RoCE CM/GSI support implemented over QED LL2: manages the special GSI QP, constructs UD/RoCE v1/v2 headers, posts LL2 TX/RX buffers, and synthesizes CQ completions for MAD traffic.
- **Important symbols/configuration:** `qedr_create_gsi_qp`, `qedr_destroy_gsi_qp`, `qedr_gsi_build_header`, `qedr_gsi_build_packet`, `qedr_gsi_post_send/recv`, `qedr_gsi_poll_cq`, LL2 callbacks `qedr_ll2_complete_tx_packet` / `qedr_ll2_complete_rx_packet`, and `qedr_store_gsi_qp_cq`.
- **Dependencies / integration / risks / study notes:** Depends on LL2 ops from QED, `ib_ud_header_*`, GID/GRH helpers, and the driver’s GSI-only CQ/QP state in `qedr_dev`; it is the RoCE-special-case path separate from normal verbs datapath. Study risks/limits: only one send WR is accepted at a time, receive path supports exactly one SGE due to LL2 limits, LL2 partial-TX failures rely on later completion for cleanup, and RoCEv2 UDP source port is hardcoded to `0`.
