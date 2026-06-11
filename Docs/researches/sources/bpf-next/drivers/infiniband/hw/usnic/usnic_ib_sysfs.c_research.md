# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_sysfs.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_sysfs.c`
Purpose: sysfs exposure for PF-level configuration and per-QPN resource/state summaries. Important symbols: PF attributes `board_id`, `config`, `iface`, `max_vf`, `qp_per_vf`, `cq_per_vf`; QPN kobject machinery with `context` and `summary` attributes; register/unregister helpers for PFs and QPs. Dependencies/integration: reads PF/VF/resource state from `usnic_ib_dev` and `usnic_ib_qp_grp`, and is invoked from PF discovery and QP-group create/destroy paths. Risks/study notes: manual kobject reference management is delicate; failure in `kobject_init_and_add` only drops a ref and otherwise suppresses sysfs visibility.
