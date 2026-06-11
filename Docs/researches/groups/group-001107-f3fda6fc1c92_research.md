## `sources/bpf-next/drivers/clk/mediatek/Makefile`
Kbuild manifest for the MediaTek clock subtree: it maps `CONFIG_COMMON_CLK_*` symbols to core objects (`clk-mtk.o`, `clk-pll.o`, `clk-gate.o`, `clk-apmixed.o`, `clk-cpumux.o`, `clk-mux.o`, `reset.o`, FHCTL objects) and SoC/subsystem leaf drivers. Integration is entirely Kconfig-driven, so study this first to see which files are generic framework pieces versus per-SoC providers; risk is build coverage fragmentation because many IP blocks only compile when their exact `CONFIG_COMMON_CLK_*` option is enabled.

## `sources/bpf-next/drivers/clk/mediatek/clk-apmixed.c`
Implements one specialized clock type, `mtk_ref2usb_tx`, as a `clk_hw` wrapper over a single MMIO register controlling `REF2USB_TX_EN/LPF_EN/OUT_EN`. Key symbols are `mtk_clk_register_ref2usb_tx()` and `mtk_ref2usb_tx_ops`; it depends on CCF registration and raw `readl/writel`, and the main study point is the fixed enable sequence with `udelay(100)`, which is timing-sensitive and not abstracted through regmap or reset helpers.

## `sources/bpf-next/drivers/clk/mediatek/clk-cpumux.c`
Defines CPU parent-selection clocks backed by regmap, via `struct mtk_clk_cpumux` and exported batch helpers `mtk_clk_register_cpumuxes()` / `mtk_clk_unregister_cpumuxes()`. It consumes `struct mtk_composite` metadata from SoC files, integrates early CPU clock routing into `clk_hw_onecell_data`, and the main risks are parent index/register-width mismatches and the duplicate-ID/partial-registration error path that relies on callers pre-sizing `clk_data` correctly.

## `sources/bpf-next/drivers/clk/mediatek/clk-cpumux.h`
Thin public header exposing only the cpumux batch register/unregister APIs and forward declarations for the relevant CCF/device-tree types. Its role is interface definition for SoC clock drivers such as MT2701; study note: the actual semantics come from `struct mtk_composite` in other headers, not from this file.

## `sources/bpf-next/drivers/clk/mediatek/clk-fhctl.c`
Frequency-hopping/SSC control implementation for PLL FHCTL blocks, with variant-specific register layouts (`fhctl_offset_v1/v2`), exported ops via `fhctl_get_ops()`, and hardware init in `fhctl_hw_init()`. The core logic is `fhctl_set_ssc_regs()` plus `hopping_hw_flow()`/`fhctl_hopping()`, which manipulate PLL DDS/postdiv registers under a spinlock and poll monitor registers; main risks are timeout-prone hardware sequences, post-divider updates partly outside the lock, and strong coupling to undocumented bitfield metadata in `struct fh_pll_data`.

## `sources/bpf-next/drivers/clk/mediatek/clk-fhctl.h`
Public interface for FHCTL support: declares `enum fhctl_variant`, the register offset table, and entry points for retrieving ops and initializing hardware. It depends on `clk-pllfh.h` types and is the ABI between generic FHCTL code and SoC-specific PLLFH descriptions; study focus is on how offset tables parameterize reused hopping logic.

## `sources/bpf-next/drivers/clk/mediatek/clk-gate.c`
Core MediaTek gate-clock implementation covering normal, inverted, no-setclr, and hardware-voter-backed gates through exported `clk_ops` tables and batch registration helpers. Important symbols are `struct mtk_clk_gate`, `mtk_clk_register_gates()`, the `mtk_clk_gate_ops_*` variants, and `mtk_clk_get_hwv_regmap()` integration; key risks are polarity mistakes, reliance on register layout metadata from SoC tables, and a visible leak path in `mtk_clk_register_gate()` when HWV ops are requested but `regmap_hwv` is missing after allocation.

## `sources/bpf-next/drivers/clk/mediatek/clk-gate.h`
Defines the gate metadata ABI: `struct mtk_gate_regs`, `struct mtk_gate`, exported ops, and the `GATE_MTK`/`GATE_MTK_FLAGS` construction macros used throughout SoC leaf drivers. This header is the central schema for register offsets, parent naming, shift positions, and per-clock flags; study note: most SoC files in this subset are almost pure data tables built from these macros.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-aud.c`
MT2701 audio-subsystem provider: four register banks (`audio0..3_cg_regs`) and a large `audio_clks[]` table mixing real gates with many `GATE_DUMMY()` placeholders. It integrates through `mtk_clk_simple_probe()` plus `devm_of_platform_populate()` for child devices, and the main study point is that parent names such as `aud_mux1_sel`, `asm_h_sel`, and `audpll_sel` come from MT2701 topckgen, so clock-tree correctness spans multiple drivers.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-bdp.c`
MT2701 BDP clock provider with two gate banks and inverse set/clear semantics (`mtk_clk_gate_ops_setclr_inv`) for display/bridge pipeline clocks. It is a plain `mtk_clk_simple_probe()` data-driven leaf plus a simple reset bank descriptor at `0x34`; risk is that these inverse semantics must match hardware exactly or enable/disable behavior in display blocks will invert.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-eth.c`
MT2701 Ethernet clock/reset provider using a single status register (`eth_cg_regs.sta_ofs = 0x30`) and `no_setclr_inv` gate ops. It exposes a reset bank at `0x34` via `mtk_clk_rst_desc`, integrates through the generic simple probe path, and depends on top-level parents such as `ethif_sel` and `ethpll_500m_ck`; main risk is reliance on direct status-bit toggling with inverted semantics.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-g3d.c`
Minimal MT2701 GPU clock provider: one gate (`g3d_core`) plus one reset bank. Integration is straightforward through `mtk_clk_simple_probe()`, with `mfg_sel` parent dependency from the main MT2701 driver; study note: this file is a clean example of the small leaf-driver pattern used repeatedly in the subtree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-hif.c`
MT2701 HIFSYS provider for USB PHY/PCIe clocks, implemented as `no_setclr_inv` gates over a shared status register and one reset bank. It depends on parents like `ethpll_500m_ck`, integrates via the generic simple probe/reset path, and the risk is again hardware-polarity sensitivity for always-on-ish infrastructure clocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-img.c`
MT2701 image-subsystem gate table with standard set/clr registers and `mm_sel` parent usage for JPEG/VENC-related image engines. It is a pure descriptor-driven provider using `mtk_clk_simple_probe()`; study note: it shows how some multimedia subdomains depend on the shared multimedia root instead of dedicated PLL parents.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-mm.c`
MT2701 multimedia/display provider using two gate banks (`disp0/disp1`) and a platform-ID-based probe path (`mtk_clk_pdev_probe`) instead of OF match data. The file encodes the DDP/MDP display pipeline clock graph, with parents like `dpi1_sel`, `apll_sel`, and `tve_sel`; risk is broad fan-out, so one bad parent or wrong gate polarity can break multiple display/audio-output blocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-vdec.c`
MT2701 video-decoder clock leaf with two inverse gate banks, one for core decode and one for larb access. It integrates through the common leaf-driver path and depends on `vdec_sel`/`mm_sel` parents from the main driver; study note: tiny file, but register polarity differs from non-video subsystems.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701.c`
Main MT2701 clock-tree definition: fixed clocks, factor clocks, top-level muxes/dividers/gates, infra/peri gate sets, early CPU mux registration, reset-controller descriptors, PLL metadata, and multi-compatible probe dispatch. Important symbols include `top_fixed_clks`, `top_fixed_divs`, `top_muxes`, `cpu_muxes`, `apmixed_plls`, `mtk_topckgen_init()`, `mtk_infrasys_init_early()`, and `mtk_pericfg_init()`; major study notes are the huge parent-name graph across subsystems, the early infra provider pattern with `ERR_PTR(-EPROBE_DEFER)` placeholders, and visible quirks worth checking against hardware docs such as reused parent arrays and swapped-looking SPI mux names.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-apmixedsys.c`
MT2712 PLL provider describing `mainpll`, `univpll`, APLLs, LVDS PLLs, CPU PLLs, and others using `mtk_pll_data` plus some per-PLL division tables. It integrates by allocating onecell data, calling `mtk_clk_register_plls()`, and publishing an OF provider; notable risk is that `clk_mt2712_apmixed_remove()` fetches `platform_get_drvdata()` but probe never stores `clk_data`, so removal appears to depend on missing driver data.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-bdp.c`
MT2712 BDP leaf provider with one no-setclr gate bank and a display/video-focused clock list. It is fully data-driven with `mtk_clk_simple_probe()`, depends on `mm_sel`, `di_sel`, and `tvd_sel` parents from the main driver, and the key study point is the denser naming convention (`bdp_*`) versus MT2701’s more literal block names.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-img.c`
MT2712 image-subsystem clock provider using `no_setclr` semantics and parent references to `mm_sel` and external `csi0`. Integration is via `mtk_clk_simple_probe()`; risk/study note: `csi0` is not defined here, so correctness depends on the top driver exporting that fixed clock name exactly.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-jpgdec.c`
MT2712 JPEG-decoder provider with inverse set/clr semantics and two clocks on a small register bank. Its role is narrow but it demonstrates a subsystem-specific root parent (`jpgdec_sel`) that is selected in the main MT2712 topckgen; risk is parent-chain debugging across files.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-mfg.c`
Single-clock MT2712 GPU/mfg provider using standard set/clr gate ops and `mfg_sel` as parent. It is mechanically simple and useful as a reference for the smallest possible `mtk_clk_simple_probe()` leaf.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-mm.c`
MT2712 multimedia provider with three gate banks covering a wide DDP/MDP/LVDS/DSI pipeline. It relies on many external parent names (`vpll_dpix`, `lvdstx`, `dsi0_lntc`, etc.) sourced from MT2712 top clocks, and the main risk is that missing or misspelled parent names surface only at runtime when clock registration resolves the tree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-vdec.c`
MT2712 video-decoder leaf exposing one core clock and two larb/imgrz clocks across two inverse gate banks. It is another simple descriptor provider; study note: compare its split-bank layout with MT2701/MT6779 vdec files to see recurring hardware design patterns.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712-venc.c`
MT2712 video-encoder leaf with three inverse gates for SMI, core VENC, and larb6 access. It depends on `mm_sel`, `venc_sel`, and `jpgdec_sel` parents from the main tree; risk is cross-subsystem parent dependency for a leaf driver that otherwise looks trivial.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2712.c`
Main MT2712 clock-tree driver: huge fixed-clock/factor/mux/divider/gate descriptions plus infra/peri/mcu descriptors and reset banks, all wired through `mtk_clk_simple_probe()`. Important symbols are `top_fixed_clks`, `top_divs`, `top_muxes`, `mcu_muxes`, `top_adj_divs`, `top_clks`, `infra_clks`, `peri_clks`, and the `mtk_clk_desc` instances; study focus is on the breadth of parent arrays, many external signal names (`clkfpc`, `clkaud_ext_i_*`, `clki2si*_mck_i`), and the descriptor-centric architecture that pushes most policy into data tables.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-apmixedsys.c`
MT6735 PLL provider defining register offsets explicitly (`ARMPLL_CON0`, `MAINPLL_CON1`, etc.) and building `apmixedsys_plls[]` with a local `PLL` macro. It uses devm-managed clock-data allocation and a devm clock provider, which is cleaner than older patterns; main study note is the SoC-local register naming and the direct mapping from datasheet offsets to `mtk_pll_data`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-imgsys.c`
MT6735 image-subsystem gate provider with a single set/clr/status bank and eight camera/image clocks. Integration is via `mtk_clk_simple_probe()` and `mtk_clk_desc`; risk is low, with the main thing to verify being the `mm_sel` parent dependency for all listed gates.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-infracfg.c`
MT6735 infra clock/reset provider combining a gate table and a mapped reset description (`rst_idx_map`) for named reset lines. It depends on `mtk_clk_simple_probe()` plus dt-binding IDs from both clock and reset headers; study note: this file is a good example of how reset-bank offsets and logical reset IDs are translated into flat bank/bit indices.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-mfgcfg.c`
Tiny MT6735 GPU clock/reset provider: one `bg3d` gate and one simple reset bank. It is almost pure metadata and useful as a minimal example of `mtk_clk_desc` carrying both clocks and resets.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-pericfg.c`
MT6735 peripheral clock/reset provider with a large gate table for UART/I2C/PWM/MSDC/USB and a two-bank reset map. It integrates through the generic simple probe path, and the main study point is how pericfg exposes both functional clocks and reset indices for serial/storage peripherals in one descriptor.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-topckgen.c`
MT6735 top clock generator: defines fixed clocks for undocumented signals, factor clocks, many mux parent arrays, and `mtk_mux` entries using `MUX_CLR_SET_UPD` and `MUX_GATE_CLR_SET_UPD`. It is descriptor-driven through `mtk_clk_simple_probe()` and `clk-mux.h`; main risks/study notes are the intentionally “best effort” modeling of unknown clocks (`rate 0`/commented guesses) and parent names like `syspll4_d2_d8` that are not defined in the visible subset and should be checked against the broader tree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vdecsys.c`
MT6735 vdec clock/reset provider with two inverse gates and a two-bank reset map for core decode and `smi_larb1`. It uses set and clear registers as both control and apparent status sources, so study the hardware semantics carefully; that register reuse is the main visible risk.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vencsys.c`
MT6735 venc leaf provider with inverse gates for larb3, VENC, JPEG encode, and JPEG decode, all parented from `mm_sel`. It is simple and data-driven; main study note is that JPEG functionality is modeled inside vencsys here rather than as a separate jpgdec leaf.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-audio.c`
MT6765 audio leaf provider with two no-setclr banks and a small set of AFE/APLL/I2S clocks. It depends on parent names exported by the MT6765 main driver (`audio_ck`, `aud_engen1_ck`) and illustrates the common MediaTek split between root audio fabric clocks and per-interface bit clocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-cam.c`
MT6765 camera-subsystem provider with standard set/clr gate ops over one bank and clocks for CAM, CAMTG, SENINF, CAMSV, and CCU. Integration is via `mtk_clk_simple_probe()`; risk is minimal beyond correct `mm_ck` parent registration in the main tree.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-img.c`
MT6765 image leaf provider exposing LARB2, DIP, FDVT, DPE, and RSC clocks with standard set/clr gating. It is another data-only descriptor consumer, and the main study note is the close naming alignment with the MM leaf, which helps trace image/data-path dependencies.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mipi0a.c`
Very small MT6765 MIPI CSI gate provider using `no_setclr_inv` semantics on register `0x80` for one clock, `mipi0a_csr_0a`. Its main role is exposing a camera PHY-side gate from a standalone provider; risk is that single-bit inverse semantics are easy to misread during bring-up.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mm.c`
MT6765 multimedia provider with one gate bank covering MDP, DISP, SMI, DSI, and image-download related blocks. It depends on both `mm_ck` and `f_f26m_ck` parents and integrates via the generic simple probe path; study note: it mixes display and image-transfer clocks in one bank, so runtime failures can cut across subsystem boundaries.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-vcodec.c`
MT6765 VCODEC leaf provider with inverse gates for larb, VENC, JPGENC, and VDEC under one register bank. It is simple descriptor-driven code, but the naming (`SET0/SET1/SET2/SET3`) suggests one register bank is fronting multiple functional engines, so gate sequencing can matter in codec bring-up.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765.c`
Main MT6765 clock driver: defines fixed/factor clocks, dozens of muxes and top/apmixed/infra gates, PLL metadata, and three probe paths selected by compatible (`apmixedsys`, `topckgen`, `infracfg`). Important symbols are the global MMIO bases `cksys_base`/`apmixed_base`, `top_muxes`, `top_clks`, `ifr_clks`, `plls[]`, and the post-registration hardware writes to `AP_PLL_CON3`, `PLLON_CON*`, and `CLK_SCP_CFG_*`; major risks are global singleton state, direct side-effect register programming in probe, and strong dependence on exact probe order and SoC-wide register semantics.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-aud.c`
MT6779 audio provider with two no-setclr banks and a broader audio clock set than MT6765, including APLL2 tuner, TDM, ASRC, high-res ADC/DAC, and third-DAC signals. It depends on multiple top-level parents (`audio_sel`, `aud_eng1_sel`, `aud_eng2_sel`, `audio_h_sel`) and is a good study target for how richer audio topologies are layered on the same generic gate framework.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-cam.c`
MT6779 camera leaf with one set/clr bank and gates for multiple larbs, SENINF, CAMSV[0-3], CCU, and a fake engine. Integration is straightforward via `mtk_clk_simple_probe()`; main study note is the expanded camera memory fabric versus smaller SoCs.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-img.c`
MT6779 image leaf with five gates for larbs, DIP, MFB, and WPE_A, all parented from `img_sel`. It is a clean descriptor-only provider; risk is mostly ensuring parent clock names line up with the unseen main MT6779 top generator.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-ipe.c`
MT6779 IPE provider exposing gates for larbs, subcom, FD, FE, RSC, and DPE. Its integration pattern matches other leaf drivers exactly, and the study value is in seeing how MediaTek split image processing between `imgsys` and `ipesys` on newer SoCs.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-mfg.c`
Single-gate MT6779 GPU clock provider for `mfg_bg3d` parented by `mfg_sel`. It is a minimal leaf and mainly reinforces the common per-subsystem descriptor pattern.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-mm.c`
MT6779 multimedia provider with two gate banks and a large display/MDP/GALS/IPU interconnect clock list. It uses platform-ID probing (`mtk_clk_pdev_probe`) rather than OF match data and depends on shared roots like `mm_sel` and `dpi0_sel`; main risk is the breadth of interconnect clocks, where a single mis-gated GALS/DL clock can cause non-obvious subsystem hangs.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-vdec.c`
MT6779 video-decoder provider with inverse-gated core and larb clocks split across two banks. It is a small leaf, but the same visible risk pattern remains: correct interpretation of inverse set/clr behavior is essential.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-venc.c`
MT6779 video-encoder provider with inverse gates for larb, core VENC, JPEG encode, and GALS. It integrates via `mtk_clk_simple_probe()` and depends on `venc_sel`; study note: this file highlights that some codec leaves include interconnect (`gals`) clocks alongside engine clocks, so enable sequencing may matter beyond the obvious core gate.
