# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.h`
- Purpose: declares the `ionic_lif_cfg` structure and related capability constants used to cache NIC/LIF RDMA configuration.
- Important symbols/config: `IONIC_VERSION`, fallback `IONIC_PAGE_SIZE_SUPPORTED`, EXPDB bit definitions, and the `ionic_lif_cfg` fields for DB pages, queue bases/counts/types, RDMA/admin opcode counts, stats type, stride limits, and EXPDB support booleans.
- Integration role: shared contract between the LIF capability extraction code and all later consumers such as device registration, admin queue setup, datapath doorbells, and stats.
- Risks: there is no classic `#define _IONIC_LIF_CFG_H_` after the include guard check, so the guard is incomplete as shown. In practice that can permit multiple inclusion bugs depending on include graph.
- Study notes: most fields are plain cached firmware/NIC capabilities; use this header to interpret `dev->lif_cfg.*` reads throughout the `ionic` sources.
