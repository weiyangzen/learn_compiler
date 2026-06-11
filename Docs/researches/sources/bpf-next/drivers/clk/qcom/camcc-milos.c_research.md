# Research: sources/bpf-next/drivers/clk/qcom/camcc-milos.c

Source group: `group-001119-78e12335f2cc`
Grouped report: `Docs/researches/groups/group-001119-78e12335f2cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-milos.c`
- Purpose: declares the Qualcomm `CAM_CC` clock controller for the Milos camera subsystem, including clock generators, branch gates, resets, and one camera top power domain.
- Important symbols/configuration: `cam_cc_pll0`..`cam_cc_pll6` define seven alpha PLLs using Lucid OLE or Rivian OLE VCO tables; `cam_cc_parent_map_*`/`cam_cc_parent_data_*` encode hardware mux selector values; `ftbl_*` tables define supported rates for BPS, CAMNOC, CCI, CPHY, CRE, ICP, MCLK, OPE, TFE, sleep, and AHB sources; `cam_cc_milos_clocks[]` is the exported clock ID map and must match the DT binding order.
- Dependencies: relies on `dt-bindings/clock/qcom,milos-camcc.h` for clock/reset indices, Qualcomm common clock helpers in `common.h`, PLL/RCG/branch helpers, `gdsc.h`, and `reset.h`. The descriptor sets `use_rpm = true`, so runtime interaction expectations are pushed into the common QCOM CC framework.
- Integration role: `cam_cc_milos_desc` bundles regmap limits, clocks, resets, GDSCs, PLL metadata, and critical CBCRs; `cam_cc_milos_probe()` delegates all registration to `qcom_cc_probe()`. This file is mostly a large static hardware description.
- Risks: the file is table-heavy and index-sensitive. Sparse mux select values in `parent_map` arrays, duplicated frequency tables, and the large `cam_cc_milos_clocks[]` mapping make off-by-one or wrong-parent bugs easy to introduce. The critical clock list is hard-coded by raw offsets (`0x25038`, `0x2505c`), so register drift would break bring-up quietly.
- Study notes: the overall pattern is “PLL/postdiv -> RCG source -> branch gate -> exported ID”. Milos is also notable for exposing many per-block camera engines (`BPS`, `CRE`, `OPE`, `TFE0-2`) and for keeping PLL programming in the common probe path instead of doing explicit per-PLL configuration in `probe()`.
