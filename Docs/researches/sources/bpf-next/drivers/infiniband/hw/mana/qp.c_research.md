# Research: sources/bpf-next/drivers/infiniband/hw/mana/qp.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/qp.c`
- Purpose: creates, modifies, destroys, and indexes raw/RSS/RC/UD/GSI QPs, including RSS vPort steering and CQ linkage for kernel UD/GSI polling.
- Key symbols/deps: `mana_ib_create_qp`, `mana_ib_modify_qp`, `mana_ib_destroy_qp`, helpers for raw/RSS/RC/UD creation, QP-table helpers `mana_table_store/remove_qp`, and `mana_ib_cfg_vport_steering`; depends on `mana_create_wq_obj`, GDMA RNIC QP creation, shadow queues, and CQ callback registration.
- Risks/study notes: user UD QPs are explicitly unsupported; RSS teardown contains a prominent best-effort warning that disabling vPort RX may fail, leaving possible bogus completions if CQ IDs are later reused; studying ownership transfers of `gdma_region` is key because raw/RSS/RNIC object creation consumes them.
