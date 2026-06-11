# Research: sources/bpf-next/drivers/infiniband/hw/mana/wr.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/wr.c`
- Purpose: posts kernel UD/GSI send and receive work requests into GDMA queues and mirrors them into shadow queues for later CQ polling.
- Key symbols/deps: `mana_ib_post_recv`, `mana_ib_post_send`, `mana_ib_post_recv_ud`, `mana_ib_post_send_ud`, `struct rdma_send_oob`; depends on `mana_gd_post_work_request`, `mana_gd_wq_ring_doorbell`, `mana_ib_ah`, and shadow-queue helpers.
- Risks/study notes: only UD/GSI and `IB_WR_SEND` are supported; max SGE count is hard-limited to `2`; `mana_ib_post_send()` declares `int err;` without initialization, so an empty WR list would return an indeterminate value.
