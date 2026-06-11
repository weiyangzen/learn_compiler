# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.c`
- Purpose: extracts RDMA-relevant capabilities and addresses from the lower-level `ionic_lif` NIC object into the RDMA-facing `ionic_lif_cfg`.
- Important symbols: `ionic_fill_lif_cfg()` populates queue bases/counts/types, page-size support, opcode counts, stats capabilities, UDMA layout, and EXPDB support flags; `ionic_get_expdb()` inspects physical CMB exposure sizes; `ionic_lif_netdev()`, `ionic_lif_fw_version()`, `ionic_lif_asic_rev()` are small adapter helpers.
- Integration role: this is the translation layer between NIC identity structures (`ident->rdma`, BARs, `qtype_info`) and the RDMA driver’s internal config used everywhere else.
- Version/config behavior: page-size capability falls back to `IONIC_PAGE_SIZE_SUPPORTED` for firmware versions older than 2.1; `cfg->udma_count` is hard-coded to 2 here; queue counts may later be reduced by admin-queue setup as the comment notes.
- Risks: the file assumes the NIC identity layout and feature bits remain stable; the hard-coded `udma_count = 2` is a visible architectural assumption.
- Study notes: read this together with `ionic_lif_cfg.h` and `ionic_ibdev.c` to see which fields are purely discovered and which are later operationally modified.
