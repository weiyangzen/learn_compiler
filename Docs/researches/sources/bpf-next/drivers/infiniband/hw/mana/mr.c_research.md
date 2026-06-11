# Research: sources/bpf-next/drivers/infiniband/hw/mana/mr.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/mr.c`
- Purpose: implements memory registration, DMA MRs, memory windows, device memory allocation, and DM-backed MRs.
- Key symbols/deps: `mana_ib_reg_user_mr`, `mana_ib_reg_user_mr_dmabuf`, `mana_ib_get_dma_mr`, `mana_ib_alloc/dealloc_mw`, `mana_ib_alloc/dealloc_dm`, `mana_ib_reg_dm_mr`, plus `mana_ib_verbs_to_gdma_access_flags` and `mana_ib_gd_create/destroy_mr`.
- Risks/study notes: the driver creates a DMA region first and then wraps it in a GDMA MR, after which ownership is assumed to move into firmware; invalid-flag handling is inconsistent across entry points (`-EINVAL` vs `-EOPNOTSUPP`), so callers must not assume uniform failure modes.
