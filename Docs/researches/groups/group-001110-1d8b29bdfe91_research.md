## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-cam.c`
Purpose: MT8188 camera clock gate provider for main camsys plus `rawa/rawb/yuva/yuvb` subdomains. Important symbols: shared `cam_cg_regs`, `GATE_CAM`, per-domain `mtk_gate` arrays, and `cam_sys_rst_desc` using a simple reset bank at `0xA0` for SMI larbs. Dependencies/integration: binds DT compatibles like `mediatek,mt8188-camsys*`, consumes parent `top_cam`, and relies on `mtk_clk_simple_probe/remove` plus MediaTek common clock helpers. Risks/study notes: correctness is almost entirely in bit/offset tables and compatible-to-desc mapping; reset support exists only on raw/yuv blocks, not main camsys.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-ccu.c`
Purpose: minimal CCU clock gate driver exposing three CCU gates. Important symbols: `ccu_cg_regs`, `GATE_CCU`, `ccu_clks`, single `ccu_desc`. Dependencies/integration: DT match `mediatek,mt8188-ccusys`, parent clock `top_ccu`, generic simple probe/remove. Risks/study notes: low-complexity table driver; any bug will be a wrong gate bit, parent, or compatible string.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-img.c`
Purpose: image subsystem gate driver for main imgsys plus WPE and DIP subblocks. Important symbols: `imgsys_cg_regs`, `GATE_IMGSYS`, per-block clock arrays, and `img_sys_rst_desc` using a simple reset bank at `0xC`. Dependencies/integration: DT compatibles `mediatek,mt8188-imgsys*`, common parent `top_img`, generic probe/remove. Risks/study notes: reset descriptor is reused across WPE/DIP subblocks, so incorrect reuse or DT binding selection would affect multiple leaf domains.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-imp_iic_wrap.c`
Purpose: gates I2C wrapper instances for three MT8188 regions. Important symbols: `imp_iic_wrap_cg_regs` with reversed set/clr offsets (`set=0xe08`, `clr=0xe04`), `GATE_IMP_IIC_WRAP`, and `CLK_OPS_PARENT_ENABLE` flag. Dependencies/integration: DT compatibles for `-c/-w/-en`, parent `top_i2c`, simple probe/remove. Risks/study notes: parent-enable semantics matter for functional I2C; the unusual set/clr ordering is an easy hardware-description mistake point.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-infra_ao.c`
Purpose: major always-on infra clock and reset provider for MT8188 peripherals. Important symbols: five gate register banks, many `GATE_INFRA_AO*` macros with critical flags, `infra_ao_rst_desc` using `MTK_RST_SET_CLR`, bank offsets from reset bindings, and sparse `infra_ao_idx_map` remapping public reset IDs to bank/bit positions. Dependencies/integration: DT compatible `mediatek,mt8188-infracfg-ao`, heavy dependence on top-level mux outputs like `top_axi`, `top_pwm`, `top_uart`; generic simple probe/remove. Risks/study notes: this is one of the highest-impact files because many clocks are marked `CLK_IS_CRITICAL`; reset mapping errors would be subtle because only selected indices are explicitly remapped.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-ipe.c`
Purpose: Image Processing Engine gate/reset provider. Important symbols: `ipe_cg_regs`, `GATE_IPE`, `ipe_sys_rst_desc` with simple reset at `0xC`, and five functional gates including `ipesys_top` and `ipe_smi_larb12`. Dependencies/integration: DT compatible `mediatek,mt8188-ipesys`, parent `top_ipe`, simple probe/remove. Risks/study notes: like other small providers, data-table accuracy dominates; reset coverage is only for SMI larb 12.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-mfg.c`
Purpose: single-gate GPU manufacturing/3D clock provider. Important symbols: `GATE_MFG` sets `CLK_SET_RATE_PARENT`, exposing `mfgcfg_bg3d` from parent `mfg_ck_fast_ref`. Dependencies/integration: DT compatible `mediatek,mt8188-mfgcfg`, simple probe/remove; depends on top clockgen to define the special GPU parent mux. Risks/study notes: GPU DVFS behavior depends on parent-rate propagation, so the flag is intentional and significant.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-peri_ao.c`
Purpose: peripheral always-on gate provider for Ethernet, flash, USB, and PCIe memory clocks. Important symbols: single `peri_ao_cg_regs`, `GATE_PERI_AO`, `peri_ao_clks`, `peri_ao_desc`. Dependencies/integration: DT compatible `mediatek,mt8188-pericfg-ao`, parents such as `top_usb_top_*`, `top_spinor`, `top_snps_eth_250m`. Risks/study notes: simple table, but these clocks sit at peripheral boundaries, so wrong parent selection would show up as device bring-up failures rather than obvious clock errors.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-topckgen.c`
Purpose: main MT8188 top clock generator: fixed clocks, fixed factors, muxes, composite dividers, a special GPU fast-ref mux, and top-level gates. Important symbols: large parent-name tables; `top_fixed_clks`, `top_divs`, `top_mtk_muxes`, `top_adj_divs`, `top_clks`; `clk_mt8188_reg_mfg_mux_notifier`; explicit manual probe/remove with staged registration and unwind. Dependencies/integration: DT compatible `mediatek,mt8188-topckgen`, common MediaTek mux/composite helpers, `clk_mux_ops`, `of_clk_add_hw_provider`; supplies parents consumed by nearly every MT8188 leaf clock driver. Risks/study notes: this is the integration center; indexed DP/eDP parents intentionally bias PLL choice, critical muxes must not be disabled, and the hand-rolled probe path makes registration-order and unwind correctness important.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vdec.c`
Purpose: video decoder clock provider for two decoder domains (`vdecsys-soc` and `vdecsys`). Important symbols: three gate register banks using inverted set/clr ops, separate `vdec1_clks` and `vdec2_clks`, per-compatible `mtk_clk_desc`. Dependencies/integration: DT compatibles `mediatek,mt8188-vdecsys-soc` and `mediatek,mt8188-vdecsys`, parent `top_vdec`, simple probe/remove. Risks/study notes: inverted gate ops are hardware-specific; mixing bank 0/1/2 bits or compatibles would mis-wire whole decoder instances.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vdo0.c`
Purpose: VDO0 display/video-output gate provider for a platform-device registered block. Important symbols: three gate banks, `GATE_VDO0_*`, DP/DSI related leaf clocks, and one rate-propagating gate `vdo0_dp_intf0_dp_intf` using parent `top_edp`. Dependencies/integration: uses `platform_device_id` plus `mtk_clk_pdev_probe/remove` instead of OF match, implying registration by platform device name `clk-mt8188-vdo0`. Risks/study notes: mixed parents (`top_vpp`, `top_dsi_occ`, `top_edp`) show this block bridges display and PHY timing; platform-ID matching differs from most DT-only drivers here.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vdo1.c`
Purpose: VDO1 gate provider for the larger downstream display pipeline. Important symbols: six gate banks, many merge/async/resize/hdr blocks, `GATE_VDO1_3_FLAGS` for `vdo1_dpintf` with `CLK_SET_RATE_PARENT`, and a separate HDMI PLL-derived gate. Dependencies/integration: platform-ID matched via `clk-mt8188-vdo1`, parent mix includes `top_vpp`, `top_dp`, `clk26m`, `hdmi_txpll`. Risks/study notes: broad fan-out makes this a likely integration hotspot for display timing; rate propagation on DP interface is deliberate and should not be dropped.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-venc.c`
Purpose: MT8188 video encoder gate driver. Important symbols: single inverted gate bank `venc1_cg_regs`, seven encoder/JPEG/GALS gates, single OF-compatible descriptor. Dependencies/integration: DT compatible `mediatek,mt8188-vencsys`, parent `top_venc`, simple probe/remove. Risks/study notes: small and table-driven; incorrect inversion or bit positions would silently flip encoder clock semantics.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vpp0.c`
Purpose: VPP0 video-processing-pipe gate provider. Important symbols: three gate banks, mostly `top_vpp` parents with warp-related outputs on `top_wpe_vpp`, and a large list of GALS/SMI/MDP interconnect clocks. Dependencies/integration: platform-ID matched as `clk-mt8188-vpp0`, uses pdev probe/remove helpers. Risks/study notes: this block spans processing and interconnect glue, so gating errors may look like path stalls rather than module-local failures.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vpp1.c`
Purpose: VPP1 gate provider for SVPP paths and relay/merge/display glue. Important symbols: two gate banks, dense SVPP1/2/3 naming, larb gates, fake engines, HDMI/DGI related clocks. Dependencies/integration: platform-ID matched as `clk-mt8188-vpp1`, parents all `top_vpp`. Risks/study notes: the repeated SVPP naming suggests multi-pipeline symmetry; review bit placements carefully because copy/paste errors would be hard to detect.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-wpe.c`
Purpose: warp-engine clock provider covering top-level WPESYS and VPP0-local WPE clocks. Important symbols: `wpe_top_cg_regs` and `wpe_vpp0_*_cg_regs` all using `no_setclr_inv` ops, two descriptors selected by compatible. Dependencies/integration: DT compatibles `mediatek,mt8188-wpesys` and `...-vpp0`, parents split between `top_wpe_vpp` and `top_img`, simple probe/remove. Risks/study notes: identical set/clr/sta offsets mean direct register bit semantics; parent split indicates separate control of system ingress and internal engines.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-apmixedsys.c`
Purpose: MT8192 analog mixed-signal clock provider registering PLLs with frequency-hopping support plus a single `mipid26m` gate. Important symbols: PLL helper macros `PLL/PLL_B`, `plls[]`, FH definitions in `pllfhs[]`, and manual probe/remove registering `pllfhs` then gates then clock provider. Dependencies/integration: DT compatible `mediatek,mt8192-apmixedsys`, uses `clk-pll`, `clk-pllfh`, and `fhctl_parse_dt("mediatek,mt8192-fhctl", ...)`. Risks/study notes: PLL register descriptions are ABI-critical; note that `platform_set_drvdata()` is never called in probe even though remove fetches it, which is a visible lifecycle bug risk.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-aud.c`
Purpose: audio subsystem gate provider plus population of child OF devices. Important symbols: three no-setclr gate banks, `aud_clks`, and custom probe/remove wrapping `mtk_clk_simple_probe/remove` with `devm_of_platform_populate` / `of_platform_depopulate`. Dependencies/integration: DT compatible `mediatek,mt8192-audsys`, parents such as `audio_sel`, `audio_h_sel`, `aud_engen*`. Risks/study notes: unlike most leaf gate drivers, this one actively instantiates children; failure after simple probe triggers explicit rollback.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-cam.c`
Purpose: camera gate provider for MT8192 main camsys and three raw subdomains. Important symbols: `cam_cg_regs`, `GATE_CAM`, four `mtk_clk_desc` objects keyed by compatible, all parents `cam_sel`. Dependencies/integration: DT compatibles `mediatek,mt8192-camsys*`, simple probe/remove. Risks/study notes: clean predecessor of later MT8188/8195 camera drivers; useful for studying SoC evolution in gate naming and domain split.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-img.c`
Purpose: MT8192 image subsystem provider for two image blocks. Important symbols: one gate bank, `img_clks` and `img2_clks`, two descriptors selected by compatible, common parent `img1_sel`. Dependencies/integration: DT compatibles `mediatek,mt8192-imgsys` and `...imgsys2`, simple probe/remove. Risks/study notes: `img2` still uses parent `img1_sel`, so naming is not a reliable indicator of independent parent topology.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-imp_iic_wrap.c`
Purpose: MT8192 I2C-wrapper gate driver for six regional wrappers. Important symbols: one register layout with `CLK_OPS_PARENT_ENABLE`, multiple per-region gate arrays, parents all `infra_i2c0`. Dependencies/integration: DT compatibles `mediatek,mt8192-imp_iic_wrap_*`, simple probe/remove. Risks/study notes: parent-enable behavior is shared across all wrappers; the driver is mostly a regional-compatible fanout table.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-ipe.c`
Purpose: MT8192 IPE gate provider. Important symbols: one set/clr gate bank, eight functional gates including larbs, SMI subcom, FD/FE/RSC/DPE/GALS, parent `ipe_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-ipesys`, simple probe/remove. Risks/study notes: compared with MT8188/8195, this version exposes more front-end blocks and no reset descriptor.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mdp.c`
Purpose: multimedia data path gate provider. Important symbols: two banks, MDP engines and async relay gates, single descriptor. Dependencies/integration: DT compatible `mediatek,mt8192-mdpsys`, parent `mdp_sel`, simple probe/remove. Risks/study notes: mostly a direct gate list; useful as the MDP-side counterpart to `clk-mt8192-mm.c`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mfg.c`
Purpose: single-gate GPU clock driver for MT8192. Important symbols: `GATE_MFG` with `CLK_SET_RATE_PARENT`, one `mfg_bg3d` gate sourced from `mfg_pll_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-mfgcfg`, simple probe/remove. Risks/study notes: pairing with `clk-mt8192.c` is essential because that file defines the two-stage MFG reference/PLL muxing.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mm.c`
Purpose: display/MM gate provider using platform-device ID matching. Important symbols: three gate banks, many display and MDP leaves, special clocks for DSI/DPI/26MHz/32kHz in bank 2. Dependencies/integration: platform device name `clk-mt8192-mm`, `mtk_clk_pdev_probe/remove`, parents mainly `disp_sel` plus `dpi_sel`, `clk26m`, `clk32k`. Risks/study notes: mixed functional and reference clocks inside one provider means rate-tree mistakes can affect both pixel path and housekeeping clocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-msdc.c`
Purpose: MSDC top clock gate provider for storage controllers and related bridges. Important symbols: one no-setclr-inv bank, gates referencing `aes_msdcfde_sel`, `infra_msdc*`, `axi_sel`, and low-frequency refs. Dependencies/integration: DT compatible `mediatek,mt8192-msdc_top`, simple probe/remove. Risks/study notes: many parents come from infra/top domains, so this block is more of a top-storage glue clock provider than a standalone controller-local gate bank.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-scp_adsp.c`
Purpose: exposes the SCP AudioDSP gate. Important symbols: one no-setclr bank and one gate `scp_adsp_audiodsp` from `adsp_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-scp_adsp`, simple probe/remove. Risks/study notes: trivial driver; useful only as a leaf consumer of the main top clock tree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-vdec.c`
Purpose: video decoder gate provider with separate normal and SOC-facing clock domains. Important symbols: three inverted gate banks, `vdec_clks`, `vdec_soc_clks`, two descriptors selected by compatible. Dependencies/integration: DT compatibles `mediatek,mt8192-vdecsys` and `..._soc`, parent `vdec_sel`. Risks/study notes: visible symmetry with later MT8195/8188 implementations; active/non-active split in MT8192 is slightly richer than MT8195.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-venc.c`
Purpose: video encoder gate provider. Important symbols: one inverted gate bank and four gates (`larb`, `venc`, `jpgenc`, `gals`). Dependencies/integration: DT compatible `mediatek,mt8192-vencsys`, parent `venc_sel`, simple probe/remove. Risks/study notes: compact table; later SoCs add more JPEG/decoder detail.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192.c`
Purpose: main MT8192 clock tree for topckgen, infra, and peri, combining fixed clocks, factors, muxes, composite audio dividers, top gates, infra gates, and reset mapping. Important symbols: very large parent tables, `top_mtk_muxes`, `top_muxes`, `infra_clks`, `peri_clks`, `top_clks`, `clk_rst_desc`, and `topck_desc` using `clk_notifier_func = clk_mt8192_reg_mfg_mux_notifier` plus `mfg_clk_idx`. Dependencies/integration: DT compatibles `mediatek,mt8192-{infracfg,pericfg,topckgen}`, generic `mtk_clk_simple_probe/remove`, numerous reset binding constants, and shared spinlock `mt8192_clk_lock`. Risks/study notes: central integration file; it mixes critical-clock policy, reset ABI, GPU mux notifier logic, and many parent-rate dependencies, so review it first when tracing SoC-wide clock behavior.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apmixedsys.c`
Purpose: MT8195 analog mixed-signal/PLL provider with FHCTL-backed frequency hopping and one SSUSB26M gate. Important symbols: `plls[]` with many PLL types, `pllfhs[]`, `PLL` helper macro, manual probe/remove registration order. Dependencies/integration: DT compatible `mediatek,mt8195-apmixedsys`, `fhctl_parse_dt("mediatek,mt8195-fhctl", ...)`, common PLL/FHCTL helpers. Risks/study notes: like MT8192, probe sets drvdata before remove, so lifecycle is cleaner; PLL register tables remain the highest-risk ABI content.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apusys_pll.c`
Purpose: standalone APU PLL provider. Important symbols: custom simplified `PLL` macro for APUSYS PLLs, four PLL descriptions, explicit probe/remove registering only PLLs and HW provider. Dependencies/integration: DT compatible `mediatek,mt8195-apusys_pll`, uses generic `mtk_clk_register_plls`. Risks/study notes: comments explain omitted fields by hardware design, making this file a good reference for reduced-feature PLL definitions.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-cam.c`
Purpose: MT8195 camera gate provider across main, MRAW, RAWA/RAWB, and YUVA/YUVB domains. Important symbols: shared gate bank, multiple per-compatible `mtk_clk_desc` tables, parents all `top_cam`. Dependencies/integration: DT compatibles `mediatek,mt8195-camsys*`, simple probe/remove. Risks/study notes: no reset descriptor here, unlike MT8188 camera blocks; domain split is broader than MT8192.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-ccu.c`
Purpose: CCU gate provider for MT8195. Important symbols: one gate bank and four gates including two CCU cores. Dependencies/integration: DT compatible `mediatek,mt8195-ccusys`, parent `top_ccu`, simple probe/remove. Risks/study notes: straightforward leaf driver.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-img.c`
Purpose: MT8195 image subsystem gate provider for main imgsys, DIP top/NR, and WPE block. Important symbols: one shared gate bank, four descriptors, parents `top_img`. Dependencies/integration: DT compatibles `mediatek,mt8195-imgsys*`, simple probe/remove. Risks/study notes: naming shows MT8195 splits image subdomains by compatible rather than by separate register layouts.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-imp_iic_wrap.c`
Purpose: MT8195 regional I2C-wrapper clock provider. Important symbols: single register layout, `CLK_OPS_PARENT_ENABLE`, two regional arrays (`_s`, `_w`). Dependencies/integration: DT compatibles `mediatek,mt8195-imp_iic_wrap_{s,w}`, parent `top_i2c`, simple probe/remove. Risks/study notes: very small, but parent-enable behavior is important for I2C bus usability.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-infra_ao.c`
Purpose: large MT8195 always-on infrastructure clock/reset provider. Important symbols: five gate banks, critical-clock flags on security, device APC, power MCU, and main peripheral bus clocks; `infra_ao_rst_desc` using `MTK_RST_SET_CLR` with sparse index remap. Dependencies/integration: DT compatible `mediatek,mt8195-infracfg_ao`, many top parents (`top_axi`, `top_pwm`, `top_tl`, `top_ufs*`, etc.), generic simple probe/remove. Risks/study notes: this is one of the main SoC integration files; comments explicitly document clocks that firmware/ATF depends on, so critical-flag changes would be dangerous.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-ipe.c`
Purpose: MT8195 IPE gate provider. Important symbols: one no-setclr bank and five gates sourced from `top_ipe`. Dependencies/integration: DT compatible `mediatek,mt8195-ipesys`, simple probe/remove. Risks/study notes: simpler than MT8188/8192 IPE variants; no reset handling is present.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-mfg.c`
Purpose: single-gate GPU clock provider. Important symbols: `mfg_bg3d` gate with `CLK_SET_RATE_PARENT`, parent `mfg_ck_fast_ref`. Dependencies/integration: DT compatible `mediatek,mt8195-mfgcfg`, simple probe/remove; paired with special fast-ref mux in topckgen. Risks/study notes: same DVFS-sensitive pattern as MT8188.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-peri_ao.c`
Purpose: peripheral always-on gate provider for Ethernet, flash/NFI, USB, and PCIe memory clocks. Important symbols: single gate bank, `peri_ao_clks`, common descriptor. Dependencies/integration: DT compatible `mediatek,mt8195-pericfg_ao`, parents like `top_usb_top_*`, `top_spinfi_bclk`, `mem_466m`. Risks/study notes: more storage-oriented than MT8188 due to `spinfi`/`nfi` gates.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-scp_adsp.c`
Purpose: SCP AudioDSP gate provider for MT8195. Important symbols: one no-setclr bank, one `scp_adsp_audiodsp` gate sourced from `top_adsp`. Dependencies/integration: DT compatible `mediatek,mt8195-scp_adsp`, simple probe/remove. Risks/study notes: minimal leaf block.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-topckgen.c`
Purpose: full MT8195 top clock generator, analogous to MT8188 but larger: fixed clocks, factors, muxes, composite audio dividers, GPU fast-ref mux, and top gates. Important symbols: extensive parent arrays; `top_mtk_muxes`, `top_adj_divs`, `top_clks`; `clk_mt8195_reg_mfg_mux_notifier`; manual probe/remove with ordered registration and unwind. Dependencies/integration: DT compatible `mediatek,mt8195-topckgen`, common mux/composite helpers, shared spinlock, and nearly all MT8195 leaf clock drivers consume parents from here. Risks/study notes: this is the key integration root; it encodes critical-clock policy, explicit DP/eDP parent indexing, many rate-propagation choices, and a bespoke GPU notifier path.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdec.c`
Purpose: MT8195 video decoder provider split into normal, `core1`, and `soc` domains. Important symbols: three inverted banks, three gate arrays, three descriptors matched by compatible. Dependencies/integration: DT compatibles `mediatek,mt8195-vdecsys`, `..._core1`, and `..._soc`, parent `top_vdec`, simple probe/remove. Risks/study notes: compared with MT8192/8188, this variant removes active/eng sub-gates and instead splits full instances by compatible/domain.
