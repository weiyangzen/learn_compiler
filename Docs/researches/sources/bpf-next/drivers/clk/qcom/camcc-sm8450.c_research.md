# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8450.c

Source group: `group-001122-79aa4b8a680b`
Grouped report: `Docs/researches/groups/group-001122-79aa4b8a680b_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8450.c`

- Purpose: SM8450/SM8475 camera clock controller driver with a larger CAM pipeline than SM8250, including `ife_2`, `sfe_0/1`, `ipe_nps/pps`, and QDSS debug clocks.
- Important symbols/configuration: nine PLLs (`cam_cc_pll0`..`pll8`), clock registry `cam_cc_sm8450_clocks[]`, reset map including QDSS/SFE resets, GDSCs for BPS/IPE/SBI/IFE0/1/2/SFE0/1/TITAN_TOP, and `cam_cc_sm8450_driver_data` carrying alpha-PLL lists plus critical CBCRs. `use_rpm = true` indicates integration with Qualcomm RPM-managed clock handling.
- Dependencies: same Qualcomm clock framework pieces as SM8250, plus `clk-pll.h`, `clk-regmap.h`, `clk-regmap-mux.h`, and `clk-regmap-divider.h`; dt IDs come from `dt-bindings/clock/qcom,sm8450-camcc.h`.
- Integration role: `qcom_cc_probe()` consumes `cam_cc_sm8450_desc`; unlike SM8250, PLLs are registered through `driver_data` instead of explicit per-PLL configure calls in probe. The descriptor also marks critical CBCR state that must survive clock disable sweeps.
- Variant handling: probe rewrites global static PLL descriptors when the compatible is `qcom,sm8475-camcc`, switching Lucid EVO blocks to Lucid OLE register layouts/init ops and swapping every PLL config to the SM8475-specific tables. `cam_cc_pll2` also changes VCO range on SM8475.
- Risks: probe-time mutation of global static structs is subtle and easy to break if more compatibles or multiple instances are introduced; some source tables have no TCXO fallback entries, so those clocks depend entirely on PLL availability; there is extensive duplication between SM8450 and SM8475 init objects, which increases maintenance burden.
- Study notes: this file shows the transition to newer Qualcomm CC driver style: `driver_data`, critical CBCR tracking, AO XO parent handling (`cam_cc_xo_clk_src` uses `DT_BI_TCXO_AO`), and compatible-specific PLL patching instead of separate driver files.
