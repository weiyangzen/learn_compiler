# Research: sources/bpf-next/drivers/interconnect/mediatek/icc-emi.h

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/mediatek/icc-emi.h`
- Purpose: shared descriptor header for MediaTek EMI ICC nodes and SoC descriptors.
- Important symbols/configuration: `struct mtk_icc_node` carries display name, endpoint type, ID, accumulated `sum_avg/max_peak`, and flex-array links; `struct mtk_icc_desc` packages a sparse node table and node count.
- Dependencies/integration: consumed by `icc-emi.c` and SoC topology files. Endpoint `ep` meanings are implemented in `mtk_emi_icc_set()`.
- Risks/study notes: `name` is `unsigned char *`, not `const char *`; visible callers use string literals, so mutability is not intended.
