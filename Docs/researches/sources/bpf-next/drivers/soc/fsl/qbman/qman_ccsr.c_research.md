# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_ccsr.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_ccsr.c`
- Global QMan CCSR driver: probes the hardware block, detects IP revision, initializes reserved private memories (FQD/PFDR), programs global scheduling/error registers, installs the QMan error IRQ, and seeds gen_pools for FQIDs/pool channels/CGR IDs.
- Key configuration is the large CCSR register map, revision-dependent constants (`QMAN_REV11`..`REV32` via `qman_ip_rev`), memory-programming path (`qm_set_memory`, `qm_init_pfdr`), error decoding (`qman_isr`, `qman_hwerr_txts`, ECIR/EADR helpers), and device-tree reserved-memory setup through `qbman_init_private_mem()`.
- Depends on `qman_priv.h`, genalloc, OF/platform APIs, IRQ APIs, and the shared globals exported to the rest of the QMan stack (`qman_ip_rev`, `qm_channel_pool1`, `qm_channel_caam`, allocator pools, cleanup state). Integration role is “global hardware before portal instances.”
- Risks/study notes: private memory re-init is intentionally conservative and marks `__qman_requires_cleanup` if BARs were already programmed, which affects later portal cleanup logic. Error logging decodes ECC metadata from register tables and disables some noisy errors permanently (`QMAN_ERRS_TO_DISABLE`). The SDQCR pool-mask loop uses `cgrid_num` as the bound, which is visible but unusual because pool channel count is tracked separately.
