# Research: sources/bpf-next/drivers/infiniband/hw/Makefile

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/Makefile`
Purpose: top-level build dispatch for InfiniBand/RDMA hardware drivers under `drivers/infiniband/hw/`.

Important symbols/configuration: `obj-$(CONFIG_...) += subdir/` entries gate each vendor driver; this patchset adds `obj-$(CONFIG_INFINIBAND_BNG_RE) += bng_re/`.

Dependencies: Kbuild config symbols from each driver’s `Kconfig`.

Integration role: makes `bng_re` part of the hardware-driver build when `CONFIG_INFINIBAND_BNG_RE` is enabled.

Risks: none in logic; only build inclusion ordering/visibility.

Study notes: this confirms `bng_re` is integrated at peer level with mlx5, bnxt_re, qedr, etc., not as a staging/experimental subtree.
