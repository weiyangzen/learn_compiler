# Research: sources/bpf-next/drivers/infiniband/hw/mana/wq.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/wq.c`
- Purpose: implements WQ objects used mainly by raw-packet RSS receive flows.
- Key symbols/deps: `mana_ib_create_wq`, `mana_ib_modify_wq`, `mana_ib_destroy_wq`, `mana_ib_create/destroy_rwq_ind_table`; depends on userspace-provided queue memory and `mana_ib_create_queue`.
- Risks/study notes: `modify_wq()` is entirely unsupported; indirection-table create/destroy are deliberate no-ops because state is consumed later during RSS QP creation rather than stored here.
