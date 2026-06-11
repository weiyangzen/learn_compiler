# Research: sources/bpf-next/drivers/infiniband/hw/mana/mana_ib.h

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/mana_ib.h`
- Purpose: central internal header for the MANA RDMA driver, defining software objects, firmware command IDs, and hardware request/response layouts.
- Key symbols/deps: `struct mana_ib_dev/pd/cq/qp/wq/mr/dm/ah`, queue-type enums, command codes like `MANA_IB_CREATE_RC_QP`, CQE/WQE structs, helper inlines `mdev_to_gc`, `mana_get_qp_ref`, `mana_ib_is_rnic`, `copy_in_reverse`.
- Risks/study notes: this file is effectively the driver ABI to GDMA/RNIC firmware; queue-ID lookup uses `MANA_SENDQ_MASK` to disambiguate SQ/RQ IDs, which is critical to completion dispatch; endianness reversal is pervasive and easy to misuse.
