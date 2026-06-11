# Research: sources/bpf-next/drivers/clk/qcom/lcc-msm8960.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lcc-msm8960.c`
- Purpose: LPASS/LCC clock-controller driver for MSM8960/APQ8064/MDM9615 audio clocks, with a larger set of I2S-style interfaces than the IPQ variant.
- Important symbols: macro families `CLK_AIF_OSR_*` generate repetitive OSR/div/bit clock objects for multiple interfaces; dual frequency tables (`*_492` and `*_393`) support two PLL4 speed plans selected at runtime by reading register `0x4`.
- Dependencies: QCOM CC framework, classic `clk_rcg`, branch/divider/mux helpers, and DT compatibility checks to patch PXO versus CXO naming for MDM9615.
- Integration role: probe optionally rewrites parent names for `qcom,lcc-mdm9615`, maps registers, selects the appropriate frequency tables based on PLL4 L value, forces PLL4 as LPASS primary PLL source with `regmap_write(0xc4, 0x1)`, then registers clocks.
- Risks: multiple global static tables are mutated during probe, so the driver assumes only one relevant instantiation or identical requirements across instances; macro-generated clocks reduce boilerplate but make per-clock register auditing harder.
- Study notes: this file is a good example of runtime frequency-plan switching in an older Qualcomm audio CC block.
