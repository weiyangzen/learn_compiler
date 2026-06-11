# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8750.c

Source group: `group-001123-1d234e7a77b3`
Grouped report: `Docs/researches/groups/group-001123-1d234e7a77b3_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8750.c`
- **Purpose:** Qualcomm CAMCC driver for `qcom,sm8750-camcc`, defining the SM8750 camera clock/power/reset topology and registering it as a platform clock controller.
- **Important symbols/configuration:** Seven `TAYCAN_ELU` PLLs (`cam_cc_pll0`..`cam_cc_pll6`) with even post-dividers on all and odd post-dividers on PLL0/PLL6. Core RCGs feed CAMNOC RT/NRT, CCI[0-2], CPHY RX, CRE, CSID, IFE-lite, IPE NPS, JPEG, OFE, TFE[0-2], AHB, XO, sleep, and ICP[0-1]. `cam_cc_camnoc_nrt_axi_clk` also enables hardware clock gating via `hwcg_reg/hwcg_bit`.
- **Dependencies:** Same Linux/QCOM clock framework stack as the SM8650 driver, but keyed by `dt-bindings/clock/qcom,sm8750-camcc.h`. `use_rpm = true` again ties the controller to Qualcomm RPM-style integration.
- **Integration role:** Models a different camera partitioning than SM8650: TFE blocks, OFE clocks/domains, dual ICP instances, and CAM_TOP AHB clocks replace some SM8650-specific blocks. Export arrays map the internal definitions onto DT-visible clock/reset/GDSC IDs consumed by camera drivers.
- **Risks:** Copy-paste drift remains the main risk, especially because many parent maps are intentionally identical and many RCG/branch instances reuse the same freq tables. GDSC flags differ across domains: `cam_cc_ipe_0_gdsc` and `cam_cc_ofe_gdsc` add `HW_CTRL_TRIGGER`, so incorrect flag edits would change power-control semantics. Fractional divisors like `1.5`, `3.5`, and `8.5` are another place where encoding mistakes would silently skew rates.
- **Study notes:** Compared with SM8650, this file is structurally simpler in PLL count but introduces more explicit fabric-facing clock consumers (`camnoc_nrt_*`, `camnoc_rt_tfe_*`, OFE). The most informative anchors are `cam_cc_sm8750_clocks[]` and `cam_cc_sm8750_gdscs[]`, because they reveal the SoC-facing exported surface immediately.
