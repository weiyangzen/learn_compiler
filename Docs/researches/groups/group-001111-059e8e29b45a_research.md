## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo0.c`
- Purpose: MT8195 VDO0 clock gate provider for display/output blocks such as OVL, COLOR, DSI, DSC, DP interface, and SMI-side async/monitor logic.
- Key symbols/config: three `mtk_gate_regs` banks (`vdo0_0/1/2_cg_regs`), `GATE_VDO0_*` macros, `vdo0_clks[]`, and `vdo0_desc`; most parents are `top_vpp`, while DSI/DP leaf clocks use `top_dsi_occ`/`top_edp`, with `CLK_SET_RATE_PARENT` on `CLK_VDO0_DP_INTF0_DP_INTF`.
- Integration/deps/risks: platform-ID driven via `mtk_clk_pdev_probe`; depends on `clk-gate.h`, `clk-mtk.h`, and MT8195 DT clock IDs. Main risk is register/bit or parent-name mismatch, especially because this driver mixes three register banks and special parent-rate propagation for DP.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdo1.c`
- Purpose: MT8195 VDO1 gate driver for a second video-output path, covering MDP RDMA, VPP merge, HDR frontend/backend, DPI/DPINTF, and HDMI-related output gating.
- Key symbols/config: five gate-reg groups (`vdo1_0`..`vdo1_4`), multiple gate ops including `mtk_clk_gate_ops_no_setclr_inv` for the `0x400` bank, and `CLK_SET_RATE_PARENT` on `CLK_VDO1_DPINTF`.
- Integration/deps/risks: registered by platform device ID with `mtk_clk_pdev_probe`; parents span `top_vpp`, `top_dp`, `clk26m`, and `hdmi_txpll`. Study the unusual `vdo1_4` bank and mixed parent domains carefully; that is where hardware-specific behavior is concentrated.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-venc.c`
- Purpose: MT8195 video encoder clock provider for two encoder instances: `vencsys` and `vencsys_core1`.
- Key symbols/config: one inverse set/clear gate bank (`venc_cg_regs`), shared `GATE_VENC` macro, separate `venc_clks[]` and `venc_core1_clks[]`, and OF match data selecting `venc_desc` vs `venc_core1_desc`.
- Integration/deps/risks: uses `mtk_clk_simple_probe` and OF compatibles instead of platform IDs. The main correctness point is that both instances reuse the same bit layout but expose different DT clock IDs/names.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp0.c`
- Purpose: MT8195 VPP0 clock gates for MDP/VPP processing, system interconnect, SMI/GALS links, and warp-engine interfaces.
- Key symbols/config: three gate banks, plain set/clear ops, and a large `vpp0_clks[]` split into functional clusters; most parents are `top_vpp`, while warp relay/async clocks use `top_wpe_vpp`.
- Integration/deps/risks: platform-ID based driver with `mtk_clk_pdev_probe`. Risks are mostly clock-tree consistency and correct mapping of interconnect-style gates (`GALS`, `SMI_*`) that are easy to misread as purely functional blocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vpp1.c`
- Purpose: MT8195 VPP1 gate driver for the secondary VPP pipeline, including SVPP blocks, merge/split logic, display relays, and HDMI/DGI-related paths.
- Key symbols/config: two gate banks and a single `vpp1_clks[]`; parents are mixed across `top_vpp`, `hdmirx_p`, `in_dgi`, `top_dgi_out`, and `clk26m`.
- Integration/deps/risks: platform-ID registered via `mtk_clk_pdev_probe`. This file is worth studying for cross-domain parentage because some gates are sourced from HDMI/DGI clocks rather than the common `top_vpp` root.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-wpe.c`
- Purpose: MT8195 Warp Engine clock provider for the main WPE wrapper plus separate `wpesys_vpp0` and `wpesys_vpp1` subdomains.
- Key symbols/config: three no-setclr inverse gate banks (`wpe_cg_regs`, `wpe_vpp0_cg_regs`, `wpe_vpp1_cg_regs`), three clock arrays, and OF match data selecting among them.
- Integration/deps/risks: uses `mtk_clk_simple_probe`; parents are `top_wpe_vpp` for wrapper clocks and `top_img` for processing subclocks. A notable study point is `wpe_vpp1_clks[]`, whose first block uses `GATE_WPE_VPP0`; that may reflect shared register layout or a copy/paste hazard.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-apmixedsys.c`
- Purpose: MT8196 root PLL provider for two APMIXED domains: the main block and GP2.
- Key symbols/config: `PLL_FENC` macro builds `mtk_pll_data` with fence-status tracking, shared enable registers (`PLLEN_ALL*`), and per-PLL status bits; `apmixed_plls[]` and `apmixed2_plls[]` are wrapped by `mtk_pll_desc`.
- Integration/deps/risks: custom probe allocates a onecell provider, registers PLLs, and exports them through OF. This is foundational infrastructure; any bad offset, fence bit, or `PLL_AO` flag here destabilizes the entire MT8196 clock tree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp0.c`
- Purpose: MT8196 `disp0` gate driver for the first display subsystem cluster.
- Key symbols/config: normal and HW voter-backed gates (`GATE_MM*` vs `GATE_HWV_MM*`), two register banks plus matching HWV banks, and `CLK_OPS_PARENT_ENABLE` on most entries. Parents are uniformly `disp`.
- Integration/deps/risks: platform-ID registration via `mtk_clk_pdev_probe`; depends heavily on HW voter register layout and the `disp` root from topckgen2. Good study targets are the many DLI/DLO async gates and where HWV vs non-HWV control was chosen.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-disp1.c`
- Purpose: MT8196 `disp1` gate driver for another display-output slice with DP/DSI/DVO/merge/split blocks.
- Key symbols/config: two register banks with HWV mirrors, all gates built by `GATE_HWV_MM10/MM11`, and mixed parents including `disp`, `clk26m`, `dp0`, and `dp1`.
- Integration/deps/risks: registered by platform ID; parent names tie directly to MT8196 top clocks. Some exposed names (`mm1_DP_CLK`, `mm1_CLK0`) are terse and hardware-facing, so DT ID usage matters more than string readability.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-imp_iic_wrap.c`
- Purpose: MT8196 I2C-wrapper clock provider for four wrapper regions: C, E, N, and W.
- Key symbols/config: one shared gate bank, per-wrapper `mtk_clk_desc`, and a special HWV path only for `CLK_IMPN_I2C7` via `impn_hwv_regs`.
- Integration/deps/risks: OF match selects the wrapper-specific descriptor and uses `mtk_clk_simple_probe`; parents come from `i2c_p`, `i2c_east`, `i2c_north`, and `i2c_west`. Main risk is asymmetry: only the north wrapper mixes HWV and non-HWV gates.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mcu.c`
- Purpose: MT8196 MCU PLL provider for separate CPU cluster, CCI, and PTP PLL control nodes.
- Key symbols/config: one generic `PLL` macro populates single-entry arrays such as `cpu_bl_plls[]` and `cci_plls[]`; probe hardcodes `num_plls = 1`.
- Integration/deps/risks: OF match data points directly at one `mtk_pll_data` array per compatible, and the driver builds a onecell provider around that single PLL. Correctness depends on each compatible mapping to a distinct MMIO region because all register offsets are identical within the file.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mdpsys.c`
- Purpose: MT8196 Multimedia Data Path clock provider for `mdpsys0` and `mdpsys1`.
- Key symbols/config: three gate banks, two large gate tables (`mdp_clks[]`, `mdp1_clks[]`), and `need_runtime_pm = true` in both descriptors. Parents are mostly `mdp`, with `clk26m` for `F26M`.
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; runtime PM matters because these are active multimedia blocks. The duplicated descriptor structure is a maintenance risk, and `GATE_MDP1` intentionally omits `CLK_OPS_PARENT_ENABLE` unlike `GATE_MDP0/2`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mfg.c`
- Purpose: MT8196 GPU PLL provider for main MFG and two shader-core PLL domains.
- Key symbols/config: one generic PLL macro with `parent_name = "mfg_eb"` and `PLL_PARENT_EN`, plus three one-entry PLL arrays selected by compatible.
- Integration/deps/risks: custom single-PLL probe mirroring the MCU driver. This depends on the top clock driver exposing `mfg_eb`; probe order and parent-name consistency are the main integration concerns.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl0.c`
- Purpose: MT8196 OVL0 clock provider for overlay/exdma/blender/output-processing and associated DMA/SMI links.
- Key symbols/config: two gate banks, both controlled through HW voter-backed set/clear ops, with all parents on `disp`.
- Integration/deps/risks: platform-ID driver using `mtk_clk_pdev_probe`. Because every gate is HWV-controlled, bad HWV offsets would affect the entire overlay domain rather than a single leaf.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ovl1.c`
- Purpose: MT8196 OVL1 clock provider, structurally mirroring OVL0 for a second overlay subsystem.
- Key symbols/config: `ovl10/11` gate banks with HWV mirrors and a large all-HWV `ovl1_clks[]` list; parents are all `disp`.
- Integration/deps/risks: platform-ID registered. This is mostly a duplicated hardware instance, so drift between OVL0 and OVL1 definitions is the main long-term review concern.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-peri_ao.c`
- Purpose: MT8196 always-on peripheral clock provider for UART, PWM, SPI, flash interface, AP DMA, and MSDC1/2 buses.
- Key symbols/config: three gate banks, one HWV bank for SPI roots, and parent names tied to topckgen outputs such as `uart`, `spi*_b`, `pwm`, `sflash`, and `msdc30_*`.
- Integration/deps/risks: OF compatible `mediatek,mt8196-pericfg-ao` with `mtk_clk_simple_probe`. This file is a good map of how top-level mux outputs feed AO peripherals; string-level parent mismatches would be immediately visible here.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-pextp.c`
- Purpose: MT8196 PCIe transmit-phy/config clock provider with reset-controller integration for one-port and two-port variants.
- Key symbols/config: `pext_clks[]` and `pext1_clks[]`, reset-bank description via `mtk_clk_rst_desc`, and DT reset ID remapping arrays (`pext_rst_idx_map`, `pext1_rst_idx_map`).
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; depends on both clock and reset dt-bindings plus `reset.h`. Reset index mapping is the highest-risk part, followed by cross-driver parent-name coupling (`tl`, `tl_p1`, `ufs_pexpt0_mem_sub`, `pextp1_usb_axi`).

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen.c`
- Purpose: primary MT8196 top clock generator, defining fixed factors, major root muxes, fenced/HWV-gated muxes, and audio composites.
- Key symbols/config: extensive register definitions, `top_divs[]`, many parent tables, `top_muxes[]`, and `top_aud_divs[]`; uses `MUX_GATE_FENC*`, `MUX_GATE_HWV_FENC*`, and divider/gate composites for audio outputs.
- Integration/deps/risks: central provider exported by `mtk_clk_simple_probe` and consumed by most other MT8196 clock drivers. This is the main place to trace parent names and fence semantics; fence-status bits, HWV done/set/clr registers, and typo-stable clock names are all critical.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-topckgen2.c`
- Purpose: secondary MT8196 top clock generator (GP2) for camera, image, display, MDP, VENC/VDEC, DVO/DP, and multimedia-infra roots.
- Key symbols/config: fixed factors from `mainpll2/univpll2/mmpll2/tvdpll*`, many multimedia parent tables, and HWV/fenced muxes keyed to `MM_HWV_CG_30..36`.
- Integration/deps/risks: exported as `mediatek,mt8196-topckgen-gp2`; downstream MT8196 media/display drivers depend on names like `disp`, `mdp`, `vdec`, and `venc`. The unusual rational `92/1473` factors for `tvdpll2_d16` and `tvdpll3_d16` are worth extra scrutiny.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ufs_ao.c`
- Purpose: MT8196 UFS AO clock and reset provider for UFSHCI, UniPro, and PHY-side always-on logic.
- Key symbols/config: two gate banks (`ufsao0/1_cg_regs`), reset-bank offsets `0x48` and `0x148`, and reset ID remapping through `ufsao_rst_idx_map`.
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; parents are `ufs`, `aes_ufsfde`, and `clk26m`. The reset map is the main ABI surface here, so bank numbering must remain aligned with `mediatek,mt8196-resets.h`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdec.c`
- Purpose: MT8196 video-decoder clock provider for two hardware views: `vdecsys` and `vdecsys-soc`.
- Key symbols/config: several gate/hwv register pairs, heavy use of `mtk_clk_gate_hwv_ops_setclr_inv`, two descriptors (`vde2_mcd`, `vde1_mcd`), and `need_runtime_pm = true`.
- Integration/deps/risks: OF-selected via compatible and registered with `mtk_clk_simple_probe`. Mixed normal/HWV/inverse semantics, plus special `CLK_IGNORE_UNUSED` larb gates and the external parent `ck_tck_26m_mx9_ck`, make this a higher-risk leaf driver.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vdisp_ao.c`
- Purpose: small MT8196 VDISP AO gate provider for display-AO config, DPC, and an SMI sub-common clock.
- Key symbols/config: one gate bank plus HWV mirror; `CLK_MM_V_SMI_SUB_SOMM0` is marked `CLK_IS_CRITICAL`, while the config/DPC gates use HWV ops.
- Integration/deps/risks: OF + `mtk_clk_pdev_probe`; parent is `disp` throughout. The critical SMI clock suggests this block participates in a systemwide always-on display path.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-venc.c`
- Purpose: MT8196 video-encoder clock provider for `vencsys`, `vencsys-c1`, and `vencsys-c2`.
- Key symbols/config: multiple gate/HWV banks, mixed inverse and non-inverse ops, `need_runtime_pm = true`, and a few special flags such as `CLK_IGNORE_UNUSED` on some XPC-control gates.
- Integration/deps/risks: OF-selected `mtk_clk_simple_probe`; parents are mainly `venc`. This file is best read as three closely related instances with slightly different leaf sets and gate semantics, so copy-drift is the main maintenance risk.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-vlpckgen.c`
- Purpose: MT8196 Very-Low-Power clock generator, combining VLP muxes, two audio PLLs, fixed factors, and probe-time tuner initialization.
- Key symbols/config: `vlp_muxes[]`, `vlp_plls[]` built with `PLL_FENC`, `vlp_divs[]`, a local spinlock, a regmap-backed custom probe, and hard-coded tuner writes to `VLP_APLL1_TUNER_CON0`/`VLP_APLL2_TUNER_CON0`.
- Integration/deps/risks: foundational VLP provider exported by OF; depends on topckgen clocks as parents and on regmap MMIO setup. The magic tuner constants are the key hardware-specific detail, and missing that write path would likely break audio-rate behavior.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apmixedsys.c`
- Purpose: MT8365 root PLL provider, including manual export of `univ_en` and `usb20_en` gates in front of the standard PLL registration.
- Key symbols/config: `PLL_B`/`PLL` macros, div tables for ARM/MFG/DSP PLLs, `plls[]`, and custom probe code that first registers two gate HWS from the raw MMIO base.
- Integration/deps/risks: `builtin_platform_driver` makes this core clock infrastructure available early. Manual creation of `CLK_APMIXED_UNIV_EN` and `CLK_APMIXED_USB20_EN` is the ABI-sensitive part because later fixed factors depend on those IDs.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apu.c`
- Purpose: MT8365 APU leaf gate driver.
- Key symbols/config: one set/clear register bank, six simple gates, and parents from top/infra clocks (`ifr_apu_axi`, `apu_sel`, `apu_if_sel`, `clk26m`).
- Integration/deps/risks: OF-simple provider via `mtk_clk_simple_probe`. Mostly low risk; the important part is cross-file parent linkage to the MT8365 main clock driver.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-cam.c`
- Purpose: MT8365 camera/image-subsystem gate provider.
- Key symbols/config: one bank, `GATE_CAM`, and eight gates covering larb, cam, camtg, senif, camsv, fdvt, and wpe, all parented from `mm_sel`.
- Integration/deps/risks: OF-simple provider keyed by `mediatek,mt8365-imgsys`. Minimal logic; errors would mainly come from DT clock ID or bit-position mismatch.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mfg.c`
- Purpose: MT8365 GPU MFG gate provider for the main 3D clock and MBIST diagnostic clock.
- Key symbols/config: two register banks, with bank 1 using `mtk_clk_gate_ops_no_setclr` at offset `0x280`; parents are `mfg_sel` and `mbist_diag_sel`.
- Integration/deps/risks: OF-simple provider. The no-setclr second bank is the main hardware-specific detail to verify.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mm.c`
- Purpose: MT8365 multimedia gate provider for MDP, DISP, DSI, DPI, SMI, and related image/display plumbing.
- Key symbols/config: two gate banks and a broad `mm_clks[]`; parents include `mm_sel`, `dpi0_sel`, `vpll_dpix`, `lvdstx_dig_cts`, and `dsi0_lntc_dsick`.
- Integration/deps/risks: platform-ID based `mtk_clk_pdev_probe`; heavily coupled to `clk-mt8365.c` fixed roots and mux outputs. This is the main place to study leaf multimedia naming on MT8365.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-vdec.c`
- Purpose: MT8365 video-decoder gate provider.
- Key symbols/config: two inverse set/clear banks, exposing just `vdec_fvdec_ck` and `vdec_flarb1_ck`, both parented from `mm_sel`.
- Integration/deps/risks: OF-simple registration. Very small surface area; inverse gate semantics are the only nontrivial point.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-venc.c`
- Purpose: MT8365 video-encoder gate provider.
- Key symbols/config: one inverse set/clear bank with two gates: encoder and JPEG encoder, both from `mm_sel`.
- Integration/deps/risks: OF-simple provider. As with `vdec`, correctness mostly reduces to bit/ID mapping.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365.c`
- Purpose: central MT8365 clock controller covering topckgen, infracfg, pericfg, and mcucfg data in one source.
- Key symbols/config: fixed roots, large factor tree, top muxes, audio dividers/gates, infra/peri gates, and a separate MCU composite mux; descriptors are selected by compatible and all share `mt8365_clk_lock`.
- Integration/deps/risks: this is the parent provider for nearly every MT8365 leaf driver. Study it together with `clk-mt8365-apmixedsys.c`; many mux tables contain `clk_null` filler entries, so only a subset of selector values correspond to usable parents.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8516-apmixedsys.c`
- Purpose: MT8516 PLL provider for ARM, MAIN, UNIV, MM, and audio PLLs.
- Key symbols/config: `PLL_B`/`PLL` macros, an MMPLL div table, `plls[]`, and a custom probe that just registers PLLs and exports a onecell provider.
- Integration/deps/risks: `builtin_platform_driver` again signals root-clock importance. The MMPLL div table is the main hardware policy encoded in this file.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8516-aud.c`
- Purpose: MT8516 audio-system gate provider for AFE/I2S/22M/24M/SPDIF/HDMI and related analog-digital blocks.
- Key symbols/config: one no-setclr gate bank, simple `GATE_AUD` macro, and parents from the MT8516 top clock tree such as `rg_aud_engen1`, `apll12_div4`, and `rg_aud_spdif_in`.
- Integration/deps/risks: OF-simple leaf driver. It is mostly a fan-out of audio roots defined in `clk-mt8516.c`, so parent-name coupling is the main thing to verify.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8516.c`
- Purpose: main MT8516 clock controller, defining fixed roots, factor clocks, top and infra muxes, audio dividers, and many top-level gate banks.
- Key symbols/config: `fixed_clks[]`, `top_divs[]`, extensive parent tables, `top_muxes[]`, `ifr_muxes[]`, `top_adj_divs[]`, and `top_clks[]`; descriptors expose `topckgen` and `infracfg`.
- Integration/deps/risks: this is the backbone provider for MT8516 leaf drivers including audsys. Many mux tables use `clk_null` placeholders, so selector legality is hardware-defined rather than obvious from the code; audio-clock debugging especially requires tracing mux -> divider -> gate chains here.
