# Research: sources/bpf-next/drivers/infiniband/hw/mana/cq.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/cq.c`
- Purpose: handles CQ creation/destruction, callback installation, kernel polling, and the software shadow-completion path used for kernel UD/GSI traffic.
- Key symbols/deps: `mana_ib_create_cq/destroy_cq`, `mana_ib_install_cq_cb/remove_cq_cb`, `mana_ib_poll_cq`, `mana_drain_gsi_sqs`, shadow-queue helpers, `mana_gd_poll_cq`; depends on `gdma_context->cq_table` and queue ownership conventions from `main.c`/`qp.c`.
- Risks/study notes: user/kernel and RNIC/raw modes diverge sharply; polling only turns hardware CQEs into software completions for QPs handled by `mana_handle_cqe()` (visible UD/GSI path), so understanding RC/raw completion behavior requires following which queues are polled by kernel vs userspace.
