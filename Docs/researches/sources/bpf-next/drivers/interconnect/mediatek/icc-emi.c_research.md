# Research: sources/bpf-next/drivers/interconnect/mediatek/icc-emi.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/mediatek/icc-emi.c`
- Purpose: common MediaTek EMI provider that aggregates bandwidth and sends DVFSRC commands for average, peak, or HRT bandwidth.
- Important symbols/configuration: `mtk_emi_icc_aggregate()` saturates `agg_avg` on overflow and mirrors results into `struct mtk_icc_node`’s `sum_avg/max_peak`; `mtk_emi_icc_set()` interprets destination endpoint `ep` values `0/1/2` as pass-through, normal EMI, or HRT EMI, issuing different `mtk_dvfsrc_send_request()` commands; probe creates nodes from a descriptor table and registers a onecell provider.
- Dependencies/integration: depends on the ICC core and MediaTek DVFSRC API. Node topology and endpoint semantics come from SoC-local static tables in sibling files.
- Risks/study notes: aggregation stores into `u64` per-node fields but the generic `agg_avg/agg_peak` API is still `u32`; saturation behavior only affects the generic aggregate output, not the per-node `u64`. `icc_link_create()` return values are ignored inside the inner loop.
