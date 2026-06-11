# Research: sources/bpf-next/drivers/clk/qcom/camcc-sm8650.c

Source group: `group-001123-1d234e7a77b3`
Grouped report: `Docs/researches/groups/group-001123-1d234e7a77b3_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sm8650.c`
- **Purpose:** Linux Qualcomm CAMCC driver for `qcom,sm8650-camcc`. It statically describes the SM8650 camera clock tree, power domains, and reset lines, then registers them through `qcom_cc_probe()`.
- **Important symbols/configuration:** Eleven PLL roots (`cam_cc_pll0`..`cam_cc_pll10`) using mostly `LUCID_OLE` ops, with `cam_cc_pll2` using `RIVIAN_EVO`; many post-dividers (`*_out_even`, `*_out_odd`); RCG sources for BPS, CRE, ICP, IFE[0-2], IFE-lite, IPE, JPEG, SFE[0-2], MCLK[0-7], CSI phy timers [0-7], debug, AHB, XO, and sleep. `cam_cc_sm8650_clocks[]`, `cam_cc_sm8650_gdscs[]`, and `cam_cc_sm8650_resets[]` are the exported inventories keyed by DT binding IDs.
- **Dependencies:** Uses Linux common clock framework types plus Qualcomm helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `gdsc.h`, `reset.h`, and `common.h`. ABI-facing numbering comes from `dt-bindings/clock/qcom,sm8650-camcc.h`. `use_rpm = true` means the controller participates in RPM-managed behavior.
- **Integration role:** Bridges device tree consumers to camera subsystem clocks such as CAMNOC, CCI, CSIPHY/CSID, IFE, SFE, BPS, ICP, IPE, JPEG, and MCLK outputs. GDSCs model camera power islands with `cam_cc_titan_top_gdsc` as the top parent for most functional blocks. `cam_cc_sm8650_driver_data` also marks critical CBCRs that must stay handled even if not directly represented as public clocks.
- **Risks:** The file is highly table-driven and repetitive, so parent-map/index mismatches, wrong `cmd_rcgr`/halt/reset offsets, or copy-paste errors are the main maintenance hazard. Fractional `F(...)` divisors like `2.5` and `7.5` require correct macro encoding. Parent ordering in `cam_cc_parent_map_*` must stay aligned with `cam_cc_parent_data_*` and the local `P_*` enum.
- **Study notes:** This variant has a broad camera topology: multiple IFE/SFE domains, 8 CSI phy timers, and many duplicated PLL blocks. A good reading path is: PLL definitions -> parent maps -> `freq_tbl` RCGs -> `clk_branch` leaves -> `cam_cc_sm8650_clocks[]` export table -> GDSCs/resets -> `qcom_cc_desc`.
