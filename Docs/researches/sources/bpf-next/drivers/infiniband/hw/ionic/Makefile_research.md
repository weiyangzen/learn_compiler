# Research: sources/bpf-next/drivers/infiniband/hw/ionic/Makefile

Source group: `group-001989-6ace521efa5e`
Grouped report: `Docs/researches/groups/group-001989-6ace521efa5e_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/Makefile`
- Purpose: compilation recipe for the ionic RDMA module.
- Important symbols/configuration: adds include path into `drivers/net/ethernet/pensando/ionic`; builds `ionic_rdma.o` from `ionic_ibdev.o`, `ionic_lif_cfg.o`, `ionic_queue.o`, `ionic_pgtbl.o`, `ionic_admin.o`, `ionic_controlpath.o`, `ionic_datapath.o`, and `ionic_hw_stats.o`.
- Dependencies: explicit include-path coupling to the Ethernet driver’s headers.
- Integration role: shows module composition and makes `ionic_admin.c` and `ionic_controlpath.c` part of the main object.
- Risks: cross-directory include dependency is fragile if the net driver layout changes.
- Study notes: for subset-A study, this file is the quickest map of major implementation partitions: admin/control/data/page-table/stats/device config.
