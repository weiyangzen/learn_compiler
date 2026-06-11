## `sources/bpf-next/drivers/clk/qcom/nsscc-qca8k.c`
Purpose: MDIO-backed Qualcomm NSS clock-controller driver for QCA8084/QCA8K switch hardware. It exposes a very large clock/reset topology through the common QCOM CC framework, but the backing register transport is unusual: clock registers live behind Clause 22 MDIO page/register accesses rather than MMIO.

Important symbols/configuration: `QCA8K_CLK_REG_BASE` and the `convert_reg_to_mii_addr()` helpers translate logical regmap offsets into MDIO page/PHY/register triplets. The file declares many `clk_rcg2`, `clk_regmap_div`, `clk_regmap_mux`, and `clk_branch` instances for MAC0..MAC5, serdes, AHB, TLMM, MDIO, and system clocks, then publishes them via `nss_cc_qca8k_clocks[]`. Resets are enumerated in `nss_cc_qca8k_resets[]`, including single-bit and bitmask resets such as `NSS_CC_GEPHY_FULL_ARES`. `nss_cc_qca8k_regmap_config` plugs custom `reg_read`, `reg_write`, and `reg_update_bits` callbacks into regmap.

Dependencies/integration: Depends on the QCOM common clock framework (`qcom_cc_really_probe`), MDIO core (`mdio_driver`, `__mdiobus_*`), regmap, GPIO reset control, and DT bindings for clock/reset IDs. Probe first enables the reference clock and optionally toggles a `"reset"` GPIO via `nss_cc_qca8k_clock_enable_and_reset()`, then instantiates a regmap over `mdiodev->bus`.

Risks: `qca8k_mii_write()` is `void`, so `qca8k_regmap_write()` cannot propagate write failures after page selection. `qca8k_regmap_update_bits()` does `val |= value` instead of `val |= (value & mask)`, relying on callers to pass pre-masked values. MDIO bus locking is manual (`disable_locking = true`), so the correctness of `bus->mdio_lock` usage is critical. The file is highly repetitive, so index/register mismatches are an obvious maintenance hazard.

Study notes: This is a good example of adapting the generic QCOM CC model to non-MMIO transport. The interesting part is not the clock topology itself, but how regmap is repurposed over MDIO paging while still allowing standard branch/divider/RCG clock objects and QCOM reset maps to work unchanged.

## `sources/bpf-next/drivers/clk/qcom/nwgcc-nord.c`
Purpose: Platform clock-controller driver for the “NWGCC” block on Nord. It mainly describes a fixed PLL, two programmable GP clocks, a set of branch/vote clocks for camera/display/video/GPU paths, and reset lines.

Important symbols/configuration: `nw_gcc_gpll0` and `nw_gcc_gpll0_out_even` provide the main and even-divided PLL outputs. `nw_gcc_gp1_clk_src` and `nw_gcc_gp2_clk_src` are shared RCGs with frequency tables at 60/100/200 MHz. Most other clocks are plain `clk_branch` gates with carefully chosen halt semantics such as `BRANCH_HALT_SKIP` or `BRANCH_HALT_VOTED`. `nw_gcc_nord_critical_cbcrs[]` identifies always-on/critical CBCRs for the framework.

Dependencies/integration: Uses the standard QCOM platform path (`qcom_cc_probe`) with a simple MMIO regmap. Integrates DT clock IDs from `qcom,nord-nwgcc.h`, reset IDs, and the common clock driver data path (`qcom_cc_driver_data`) to mark critical clocks.

Risks: The file is mostly data, so correctness depends on register offsets, halt types, and enable masks being exact. Some branches use different enable and halt registers or vote registers (`0x76000` for GPU source gates), which is easy to misread when debugging enable flow.

Study notes: Compared with more complex video/serial/GDSC drivers, this is a relatively pure “clock catalog” file. The useful pattern to study is how critical CBCRs are fed into `driver_data` without requiring explicit clock objects for those always-on paths.

## `sources/bpf-next/drivers/clk/qcom/q6sstop-qcs404.c`
Purpose: QCS404 Q6 subsystem top clock-controller driver. It exposes two register regions under one device: a main Q6SSTOP CC block and a TCSR block, each with its own `qcom_cc_desc`.

Important symbols/configuration: The main clocks are simple branch gates such as `lcc_q6ss_axim_cbc_clk`, `lcc_q6ss_ahbm_cbc_clk`, and `lcc_q6ss_bcr_sleep_clk`; `Q6SSTOP_BCR_RESET` is the only reset in the visible map. `tcsr_lcc_csr_cbcr_clk` is registered through the separate `tcsr_qcs404_desc`. Probe uses `qcom_cc_probe_by_index(pdev, 1, ...)` and then `qcom_cc_probe_by_index(pdev, 0, ...)`, so device resources are expected in indexed order.

Dependencies/integration: Depends on PM runtime and PM clock helpers. It explicitly creates a PM clock domain, adds the interface clock via `pm_clk_add(&pdev->dev, NULL)`, resumes runtime PM, then registers both clock-controller sub-blocks.

Risks: `q6sstop_regmap_config.name` is mutated globally during probe before each indexed registration, which is simple but not ideal if multiple instances ever appear. Probe order depends on DT resource indexing being stable. Runtime-PM bring-up is mandatory for register access; failures there block the whole controller.

Study notes: This file is a compact example of a single Linux device registering multiple QCOM CC domains. The interesting detail is not the clocks themselves, but the two-descriptor probe flow and the explicit PM-runtime sequencing around it.

## `sources/bpf-next/drivers/clk/qcom/reset.c`
Purpose: Shared implementation of the Qualcomm reset-controller operations used by many clock-controller drivers.

Important symbols/configuration: `qcom_reset()` performs assert, waits `udelay` microseconds (default 1 via `fsleep`), then deasserts. `qcom_reset_set_assert()` computes a mask from either `bitmask` or `BIT(bit)`, updates the regmap, and reads the register back to flush the write. `qcom_reset_ops` exports `.reset`, `.assert`, and `.deassert`.

Dependencies/integration: Tied to `struct qcom_reset_controller` from `reset.h`, Linux regmap, and the generic reset-controller framework. All per-SoC reset tables feed into this common logic.

Risks: `qcom_reset_set_assert()` ignores `regmap_update_bits()` and `regmap_read()` return values and always returns 0, so hardware or bus failures are silently lost. `qcom_reset()` also ignores the results of the internal assert/deassert calls.

Study notes: The API is intentionally tiny; most SoC-specific work lives in reset maps, not here. The main implementation detail worth remembering is the readback flush after writes and the support for both single-bit resets and wider `bitmask` resets.

## `sources/bpf-next/drivers/clk/qcom/reset.h`
Purpose: Small header defining the QCOM reset-map schema and controller wrapper used by the common reset implementation.

Important symbols/configuration: `struct qcom_reset_map` carries `reg`, `bit`, optional `udelay`, and optional `bitmask`. `struct qcom_reset_controller` bundles the reset map, backing regmap, and embedded `reset_controller_dev`. `to_qcom_reset_controller()` provides the standard container cast, and `qcom_reset_ops` is declared extern.

Dependencies/integration: Consumed by SoC clock-controller source files that publish reset tables, and by `reset.c` which implements the operations.

Risks: The dual `bit`/`bitmask` scheme is flexible but requires callers to populate fields consistently; nothing in the header enforces mutual exclusivity.

Study notes: This header captures the abstraction boundary cleanly: SoC drivers only need to supply tables of offsets/bits, while behavior is centralized in `reset.c`.

## `sources/bpf-next/drivers/clk/qcom/segcc-nord.c`
Purpose: Nord “SE GCC” clock-controller driver for serial engines, Ethernet MACs, QUPv3 wrappers, and related power domains.

Important symbols/configuration: Four fixed LUCID_OLE PLLs (`se_gcc_gpll0/2/4/5`) seed multiple parent maps. The file defines Ethernet clocks for EMAC0/1 (`*_phy_aux`, `*_ptp`, `*_rgmii`, `*_eee`) and a large set of QUPv3 wrapper source clocks (`se_gcc_qupv3_wrap{0,1}_s{0..6}_clk_src`) using DFS-aware RCGs. Branch gates for wrappers, cores, AHBs, and serial engines are published through `se_gcc_nord_clocks[]`. `se_gcc_emac0_gdsc` and `se_gcc_emac1_gdsc` model power domains, while `se_gcc_nord_dfs_clocks[]` registers DFS metadata.

Dependencies/integration: Uses QCOM CC framework plus GDSC support. Integrates DT clock IDs, reset IDs, and DFS driver data through `qcom_cc_driver_data`.

Risks: This file is register-dense and repetitive; source/branch mismatches are the main maintenance risk. QUPv3 source clocks intentionally use `clk_rcg2_shared_no_init_park_ops`, so understanding hardware-owned initialization matters when debugging unexpected rates. The many PLL parents make parent-map correctness especially important.

Study notes: This is a representative high-complexity QCOM CC driver: fixed PLL catalog, many shared RCGs, optional DFS exposure, and GDSC integration in one descriptor. The QUPv3 source-clock patterns are the most reusable part.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-eliza.c`
Purpose: Minimal TCSR clock-reference enable controller for Eliza. It just exposes gate bits that distribute a reference clock to HDMI, PCIe, UFS, and USB consumers.

Important symbols/configuration: Each `clk_branch` (`tcsr_hdmi_clkref_en`, `tcsr_pcie_0_clkref_en`, etc.) gates one register bit and uses `BRANCH_HALT_DELAY`, reflecting delayed hardware settling instead of true halt status. The regmap is tiny (`max_register = 0x1c`).

Dependencies/integration: Standard platform QCOM CC registration via `qcom_cc_probe`; DT binding IDs come from `qcom,eliza-tcsr.h`.

Risks: Very little logic, so errors are almost entirely address/ID mismatches. All branches are modeled as clocks even though they behave more like reference-clock enables; consumers must treat them accordingly.

Study notes: Good example of a “TCSRCC” pattern: no PLLs, no resets, no GDSCs, just simple branch gates standing in for reference-distribution controls.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-glymur.c`
Purpose: Similar TCSR reference-clock controller for Glymur, covering eDP, multiple PCIe ports, USB2/USB3/USB4 reference outputs.

Important symbols/configuration: Thirteen `clk_branch` gates, all with `BRANCH_HALT_DELAY`, are published in `tcsr_cc_glymur_clocks[]`. Despite many extra includes, the visible implementation uses only branch clocks and a simple MMIO regmap (`max_register = 0x94`).

Dependencies/integration: Standard `qcom_cc_probe` platform integration with DT bindings `qcom,glymur-tcsr.h`.

Risks: The include list suggests this may have been copied from a heavier template; unused includes are harmless but make the file look more complex than it is. As with other TCSRCC files, correctness hinges on register offsets.

Study notes: The core pattern is identical to other TCSR drivers; the variation is just endpoint count and address layout.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-kaanapali.c`
Purpose: TCSR reference-clock enable controller for Kaanapali/SM8750-family hardware.

Important symbols/configuration: Four branches gate PCIe0, UFS, USB2, and USB3 reference clocks. The register block is sparse relative to active offsets (`0x15044` etc.), so `max_register` is set much higher (`0x3d000`) than the active range.

Dependencies/integration: Standard QCOM CC platform probe with DT bindings from `qcom,sm8750-tcsr.h`.

Risks: `tcsr_pcie_0_clkref_en` has no explicit parent while the others reference `DT_BI_TCXO_PAD`; that may be intentional because the bit acts as a pure gate, but it is an asymmetry worth checking when comparing with sibling drivers. Unused mux/divider includes indicate template reuse.

Study notes: This file shows that TCSR clock-ref drivers sometimes model only the gate and not the parent relationship, depending on how the binding is expected to be consumed.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-nord.c`
Purpose: Nord TCSR reference-clock controller for DP RX/TX blocks, PCIe, UFS, multiple USB ports, and UX SGMII lanes.

Important symbols/configuration: Fifteen `clk_branch` gates expose one bit each, again using `BRANCH_HALT_DELAY`. Address spacing is wide and segmented (`0x8`, `0x1008`, `0x3008`, `0xa008`...), reflecting separate TCSR subregions. All clocks are collected in `tcsr_cc_nord_clocks[]`.

Dependencies/integration: Standard QCOM CC platform driver with `qcom,nord-tcsrcc.h` binding IDs.

Risks: The file is mechanically simple but easy to get wrong because the offsets are sparse and nonuniform. Large `max_register` is necessary even though only a few registers are touched.

Study notes: Another pure “distribution enable” controller; the interesting point is the noncontiguous register layout, not the clock structures themselves.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8550.c`
Purpose: TCSR reference-clock controller shared by SM8550 and SAR2130P, with slightly different clock catalogs.

Important symbols/configuration: Six branch gates exist in the source, but `tcsr_cc_sar2130p_clocks[]` exposes only the PCIe and USB entries, while `tcsr_cc_sm8550_clocks[]` also exposes UFS and UFS pad clocks. Match data stores the chosen descriptor. Probe maps registers with `qcom_cc_map()`.

Dependencies/integration: Uses match-data-driven selection between two `qcom_cc_desc` tables and registers through `qcom_cc_really_probe`.

Risks: Probe always calls `qcom_cc_really_probe(&pdev->dev, &tcsr_cc_sm8550_desc, regmap)` even when the match data pointed to `tcsr_cc_sar2130p_desc`. That means SAR2130P gets the SM8550 clock catalog after using the SAR2130P map descriptor for mapping, which looks like a real bug or at minimum an inconsistency. `tcsr_pcie_0_clkref_en` also lacks explicit parent data unlike the other branches.

Study notes: The notable study point here is the match-data bug pattern: separate descriptors are defined, but only one is actually used for final registration.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8650.c`
Purpose: TCSR reference-clock controller for SM8650 and “milos” variants.

Important symbols/configuration: Exposes six branch gates for PCIe0/1, UFS, UFS pad, USB2, and USB3. Probe contains a compatibility-specific fixup for `qcom,milos-tcsr`: it rewrites the `tcsr_ufs_clkref_en` register offset to `0x31118` and nulls the USB2/USB3 clock entries.

Dependencies/integration: Standard QCOM CC platform registration with runtime mutation driven by `of_device_is_compatible()`.

Risks: Probe mutates global static clock descriptors and the global `tcsr_cc_sm8650_clocks[]` array in place. That is simple for a single-instance SoC driver but is not reentrant and would behave poorly if multiple compatible devices were ever instantiated or reprobed differently. The “milos” fixup also repurposes a UFS clock register onto what was originally the USB2 address, so cross-checking DT expectations is important.

Study notes: This is a concrete example of a Qualcomm driver carrying small SKU-specific variations by patching shared static data at probe time rather than duplicating whole tables.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8750.c`
Purpose: SM8750 TCSR reference-clock controller with four simple enables.

Important symbols/configuration: Branch gates for PCIe0, UFS, USB2, and USB3, using `BRANCH_HALT_DELAY`. Register space is very compact (`0x0`, `0x1000`, `0x2000`, `0x3000`).

Dependencies/integration: Standard QCOM CC platform probe and `qcom,sm8750-tcsr.h` IDs.

Risks: `tcsr_pcie_0_clkref_en` again omits explicit parent data unlike the others. Otherwise the file is almost entirely table-driven.

Study notes: This is the stripped-down version of the TCSRCC pattern and is useful as a baseline when comparing with larger per-SoC TCSR drivers.

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-x1e80100.c`
Purpose: TCSR reference-clock controller for X1E80100 with a broader set of high-speed I/O consumers.

Important symbols/configuration: Branch gates cover eDP, several PCIe topologies (`2L_4`, `2L_5`, `8L`, `4L`), USB3 multiport, USB2 ports, UFS PHY, and USB4 ports. All use delayed halt semantics and explicit `DT_BI_TCXO_PAD` parents.

Dependencies/integration: Standard platform registration through `qcom_cc_probe` and DT IDs from `qcom,x1e80100-tcsr.h`.

Risks: Like the other TCSRCC files, it is mostly susceptible to wrong offsets or ID ordering. The naming encodes topology directly, so mismatched DT bindings would be particularly confusing.

Study notes: This file shows how the same simple gate abstraction scales to a larger I/O matrix without adding PLL, reset, or power-domain complexity.

## `sources/bpf-next/drivers/clk/qcom/turingcc-qcs404.c`
Purpose: QCS404 Turing subsystem clock-controller driver. It exposes a handful of always-on/Q6-related branch clocks and integrates with runtime PM.

Important symbols/configuration: The visible clocks are `turing_wrapper_aon_cbcr`, `turing_q6ss_ahbm_aon_cbcr`, `turing_q6ss_q6_axim_clk`, `turing_q6ss_ahbs_aon_cbcr`, and `turing_wrapper_qos_ahbs_aon_cbcr`. Some use `clk_branch2_aon_ops`, distinguishing always-on semantics. The regmap range is modest (`max_register = 0x23004`).

Dependencies/integration: Probe mirrors the PM-runtime/PM-clock pattern from other remote-subsystem drivers: enable runtime PM, create PM clock container, add iface clock, resume, then `qcom_cc_probe()`.

Risks: No reset/GDSC logic is present, so power sequencing is entirely delegated to PM runtime and external clocks. Misuse of AON vs non-AON branch ops would affect suspend behavior.

Study notes: This is another good example of a minimal clock controller whose complexity lies more in PM integration than in the clock tree itself.

## `sources/bpf-next/drivers/clk/qcom/videocc-glymur.c`
Purpose: Glymur video clock controller. It models one TAYCAN_EKO_T PLL, multiple video MVS clocks, sleep/XO sources, GDSCs, resets, and a small hardware-specific register tweak hook.

Important symbols/configuration: `video_cc_pll0` is configured for 720 MHz. `video_cc_mvs0_clk_src` is the main performance source with several high rates; `video_cc_mvs0_div_clk_src`, `video_cc_mvs0c_div2_div_clk_src`, and `video_cc_mvs1_div_clk_src` are read-only dividers. Branch clocks expose MVS0/MVS0C/MVS1 plus freerun and shift clocks. `video_cc_mvs0_gdsc`, `video_cc_mvs0c_gdsc`, and `video_cc_mvs1_gdsc` describe power domains. `video_cc_glymur_driver_data` also marks critical CBCRs and installs `clk_glymur_regs_configure()` to set `CTRL_IN`.

Dependencies/integration: Standard QCOM CC platform probe with RPM-backed power handling (`use_rpm = true`). Uses alpha PLL support, GDSCs, resets, and driver-data hooks.

Risks: Some frequency table entries exceed the visible PLL’s configured 720 MHz nominal setup, so rate feasibility depends on dynamic PLL behavior or later reconfiguration outside the visible snippet. Divider ops are read-only, so rates are effectively hardware-defined downstream. The custom register poke at `0x9f24` is magic-number-heavy and hardware-specific.

Study notes: This file is a strong example of the “full-featured” video CC pattern: PLL + source RCGs + read-only dividers + GDSCs + resets + custom post-map programming.

## `sources/bpf-next/drivers/clk/qcom/videocc-kaanapali.c`
Purpose: Kaanapali video clock controller with four PLLs and several parallel MVS subdomains (`mvs0`, `mvs0a`, `mvs0b`, `mvs0c`, plus VPP blocks).

Important symbols/configuration: `video_cc_pll0..3` feed separate RCGs for the different MVS pipelines. `video_cc_mvs0_freerun_clk` is a `clk_mem_branch`, which adds memory-enable/ack handling around a normal branch gate. Multiple GDSCs represent the main MVS, VPP0/VPP1, MVS0A, and MVS0C power islands. `clk_kaanapali_regs_configure()` sets a sync bit in `0x9f24` and programs `ACCU_CFG_MASK` across several CFG3 registers per hardware recommendation.

Dependencies/integration: Uses the full QCOM CC stack: alpha PLLs, GDSCs, resets, RPM-backed probing, and driver-data callbacks for critical CBCRs and custom register initialization.

Risks: This is one of the denser visible files. Correctness depends on aligning each clock with the right PLL domain and GDSC parentage. The custom config hook is opaque without hardware docs. `clk_mem_branch` is less common than plain branches, so debugging freerun-clock behavior requires understanding both branch and memory-ack semantics.

Study notes: Study this file for advanced QCOM CC idioms: multiple performance PLLs in one controller, memory-backed branches, and early register conditioning for power-domain handshake timing.

## `sources/bpf-next/drivers/clk/qcom/videocc-milos.c`
Purpose: Milos video clock controller with one LUCID_OLE PLL, MVS0/MVS0C clocks, sleep/XO sources, resets, and two GDSCs.

Important symbols/configuration: `video_cc_pll0` is configured for 604.8 MHz. Notably, `video_cc_ahb_clk_src` and `video_cc_sleep_clk_src` use AO parents (`DT_BI_TCXO_AO`, `DT_SLEEP_CLK`) while other sources use the normal TCXO parent. `video_cc_mvs0_div_clk_src` and `video_cc_mvs0c_div2_div_clk_src` are read-only dividers. Critical CBCRs are tracked via `video_cc_milos_driver_data`.

Dependencies/integration: Standard QCOM video CC integration with GDSCs, reset maps, RPM backing, and one alpha PLL.

Risks: The mixed AO/non-AO parent usage is intentional but easy to overlook when analyzing always-on behavior. The visible clock catalog is smaller than other video CC drivers, so missing clocks compared with siblings are likely by design, not omission.

Study notes: A good middle ground between simple and complex video CC drivers. The AO parent split is the main architectural detail to remember.

## `sources/bpf-next/drivers/clk/qcom/videocc-qcs615.c`
Purpose: QCS615 video clock controller exposing a single PLL, Venus core clocks, sleep clocking, two GDSCs, and resets.

Important symbols/configuration: `video_pll0` is an older-style default alpha PLL with explicit `alpha_en_mask`, VCO bits, and auxiliary outputs in the parent map. `video_cc_venus_clk_src` drives both `video_cc_vcodec0_core_clk` and `video_cc_venus_ctl_core_clk`. `video_cc_sleep_clk_src`/`video_cc_sleep_clk` model the sleep reference path. `vcodec0_gdsc` and `venus_gdsc` provide the power domains.

Dependencies/integration: Standard platform QCOM CC probe with driver data carrying PLL registration and one critical CBCR (`VIDEO_CC_XO_CLK` at `0xab8`).

Risks: The `video_cc_parent_data_1[]` table lists the same PLL hardware three times to represent main/aux/aux2 outputs; that matches the parent map but can be confusing because distinct outputs are not separate `clk_hw` objects here. Frequency-table entries like `4.5` divisors rely on the clock macro machinery and are easy to misread.

Study notes: Useful for comparing older Venus-style video blocks against newer MVS-oriented controllers. The parent-map modeling of multiple logical PLL outputs through one hardware object is the notable visible pattern.

## `sources/bpf-next/drivers/clk/qcom/videocc-sa8775p.c`
Purpose: SA8775P/QCS8300 video clock controller with dual PLLs, dual MVS/MVS-C domains, observation clocks, GDSCs, and explicit runtime-PM-managed probe.

Important symbols/configuration: `video_pll0` and `video_pll1` are LUCID_EVO PLLs. `video_cc_mvs0_clk_src` and `video_cc_mvs1_clk_src` feed the two main domains; companion dividers and `*_c_div2_div_clk_src` nodes drive the “c” clocks. `video_cc_sm_div_clk_src` and `video_cc_sm_obs_clk` expose a small observation path. Probe configures both PLLs, optionally rewrites `video_cc_mvs0c_div2_div_clk_src.reg` to a div-3 on QCS8300, and force-enables AHB/SLEEP/XO branches with `qcom_branch_set_clk_en()` before probing.

Dependencies/integration: Relies on runtime PM, `qcom_cc_map()`, direct PLL configuration helpers, GDSCs, reset maps, and compatibility checks between SA8775P and QCS8300.

Risks: Probe writes directly into hardware before the generic registration step, so failures later may leave side effects. The compatibility-specific divider write changes only one path and only on QCS8300; rate mismatches between related clocks are a possible bring-up pitfall. Unlike several sibling video CC drivers, the descriptor here does not carry driver-data metadata for critical CBCRs or PLL lists; probe handles key setup manually.

Study notes: This file is valuable for studying “manual pre-probe conditioning” patterns: runtime PM resume, PLL programming, SoC-specific divider fixups, and explicit always-on branch enables ahead of `qcom_cc_really_probe()`.

## `sources/bpf-next/drivers/clk/qcom/videocc-sc7180.c`
Purpose: SC7180 video clock controller for a classic Venus/vcodec setup.

Important symbols/configuration: One FABIA PLL (`video_pll0`) feeds `video_cc_venus_clk_src`, which in turn drives `video_cc_vcodec0_core_clk` and `video_cc_venus_ctl_core_clk`. `venus_gdsc` and `vcodec0_gdsc` are simple power domains, with `vcodec0_gdsc` marked `HW_CTRL_TRIGGER`. Probe constructs a local `video_pll0_config`, configures the PLL, and force-enables `VIDEO_CC_XO_CLK` at register `0x984`.

Dependencies/integration: Uses `qcom_cc_map()` + `qcom_cc_really_probe()` rather than the simpler `qcom_cc_probe()`, because it needs explicit PLL setup first. Depends on FABIA PLL support and GDSCs.

Risks: PLL configuration is built imperatively inside probe rather than from a static `alpha_pll_config`, which is easy to miss when comparing with newer drivers. The always-on XO write is a raw `regmap_update_bits()` with a magic offset and no named clock object in the visible file.

Study notes: This is a useful older baseline for the video CC family: fewer abstractions, one PLL, one source RCG, a couple of branch clocks, and explicit probe-time hardware setup before framework registration.
