# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/cm.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/cm.c`
- Purpose: virtualizes CM message IDs for SR-IOV, translating between slave-visible CM IDs and physical/host IDs and cleaning mappings after disconnect/reject timeouts.
- Key symbols/deps: RB-tree/xarray-backed `id_map_entry`, `rej_tmout_entry`, `mlx4_ib_multiplex_cm_handler`, `mlx4_ib_demux_cm_handler`, `mlx4_ib_cm_paravirt_init/clean`; depends on CM MAD layouts, workqueue-driven timeout cleanup, and GID-to-slave resolution.
- Risks/study notes: CM attribute-specific ID extraction is fragile because SIDR and non-SIDR messages use different fields; lifecycle relies on delayed cleanup after DREQ/REJ, so stale mappings and timeout races are the primary things to trace.
