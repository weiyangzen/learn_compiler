# Research: sources/bpf-next/drivers/infiniband/hw/mana/ah.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/ah.c`
- Purpose: creates and destroys address handles for RoCE UD traffic by preparing a DMA-backed AV buffer.
- Key symbols/deps: `mana_ib_create_ah`, `mana_ib_destroy_ah`, `struct mana_ib_ah`, `struct mana_ib_av`; depends on `rdma_ah_*` helpers, GID network type detection, and `mdev->av_pool`.
- Risks/study notes: only kernel-created RoCE+GRH AHs are accepted (`udata` rejected); firmware format wants fields byte-reversed via `copy_in_reverse`; IPv4 handling is asymmetric because `dest_ip` gets `::ffff:` prefix bytes but `src_ip` only copies the last 4 bytes.
