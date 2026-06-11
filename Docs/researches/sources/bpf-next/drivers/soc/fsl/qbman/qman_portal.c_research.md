# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_portal.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_portal.c`
- Per-portal platform driver: maps CE/CI portal windows, assigns portals to CPUs, creates affine portals through `qman_create_affine_portal()`, sets interrupt routing, manages CPU hotplug affinity updates, and performs one-time cleanup of stale frame queues after kexec-style reuse.
- Important symbols are `qman_dma_portal`, `portal_cpus`, `qman_lock`, `portal_set_cpu()`, `init_pcfg()`, CPU hotplug callbacks, and `qman_portal_probe()`. Build-time flags `CONFIG_FSL_DPA_PIRQ_SLOW` and `CONFIG_FSL_DPA_PIRQ_FAST` decide which portal IRQ sources run interrupt-driven versus poll-driven.
- Depends on `qman_priv.h`, OF/platform resource mapping, DMA mask setup, IRQ affinity, optional PAMU/IOMMU stashing configuration, and shared portal/global state from `qman.c` and `qman_ccsr.c`.
- Risks/study notes: CPU assignment is first-free in `portal_cpus`, not topology-aware. Cleanup after reused hardware is potentially expensive because it walks all FQIDs and calls `qman_shutdown_fq()` once all portals are probed. `__qman_portals_probed` mixes “all portals assigned” and “probe failed” state in one integer sentinel.
