# Research: sources/bpf-next/include/dt-bindings/clock/qcom,milos-camcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,milos-camcc.h`
Purpose: DT binding IDs for the Milos camera clock controller. Important symbols cover PLLs, CAMNOC, CCI, CSIPHY/PHYTIMER, MCLK, BPS/OPE/TFE/CRE/ICP blocks plus reset and `CAM_CC_CAMSS_TOP_GDSC` IDs; these integers are ABI for DTS consumers and the matching provider driver. Dependencies/integration: standalone header used from devicetree; main risks are renumbering, and mixing functional clocks with `*_CLK_SRC` or reset IDs.
