# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_type.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_type.h`
- VF-family constants for NGBE virtual functions.
- Important values: VF PCI IDs, `NGBEVF_MAX_MSIX_VECTORS = 1`, single RX/TX queue, and small default descriptor counts.
- Integration role: constrains VF init in `ngbevf_main.c`.
- Study note: the single-vector/single-queue limit matches the thin VF implementation and simplifies shared VF code paths.
