## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779.c`
- Purpose: MT6779 main clock driver covering `apmixed`, `topckgen`, and `infracfg_ao`. It defines PLLs, fixed/factor clocks, top-level mux trees, audio composite dividers, and large infra gate tables, then exposes them through OF clock providers.
- Important symbols/config: `top_fixed_clks`, `top_divs`, many `*_parents[]` arrays, `top_muxes`, `top_aud_muxes`, `top_aud_divs`, `infra_clks`, `apmixed_clks`, `plls`; critical paths are explicitly marked with `CLK_IS_CRITICAL` (`axi_sel`, `spm_sel`, `sspm_sel`, `apmixed_appll26m`). Probes split by compatible string via `of_match_clk_mt6779` and `clk_mt6779_probe()`.
- Dependencies/integration: Uses MediaTek common clock helpers from `clk-gate.h`, `clk-mtk.h`, `clk-mux.h`, `clk-pll.h`; clock IDs come from `dt-bindings/clock/mt6779-clk.h`. `clk_mt6779_top_probe()` maps registers, registers mux/composites with `mt6779_clk_lock`; infra uses generic `mtk_clk_simple_probe`.
- Risks: This file is table-heavy and tightly coupled to register offsets and parent-name strings; any typo silently misroutes clocks. Several gate parents reference clocks defined elsewhere in the tree, so registration order and DT partitioning matter. There is no visible unregister path for the arch-initcall drivers.
- Study notes: Read as three subsystems: PLL roots, top clock selection fabric, then consumer-domain gates. Follow parent-name strings to understand dataflow from PLLs to buses/peripherals.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-apmixedsys.c`
- Purpose: MT6795 `apmixedsys` driver defining PLLs plus FHCTL-backed spread/frequency-hopping support, and a special `ref2usb_tx` clock.
- Important symbols/config: `plls[]` uses a local `PLL()` macro with `MT6795_CON0_EN` and `MT6795_CON0_RST_BAR`; `pllfhs[]` binds PLL IDs to FHCTL offsets and tuning masks; `clk_mt6795_apmixed_setup_md1()` clears MD1 power/isolation bits in `REG_AP_PLL_CON7`.
- Dependencies/integration: Depends on `clk-fhctl.h`, `clk-pllfh.h`, `clk-pll.h`, and MTK clock core. Probe parses `"mediatek,mt6795-fhctl"`, registers PLLFH clocks, registers `ref2usb_tx`, adds an OF provider, then performs MD1 bring-up.
- Risks: MD1 setup writes are hardware-sequenced but undocumented here; wrong ordering or future SoC revisions could break modem stability. Cleanup paths are explicit, but correctness depends on `platform_get_drvdata()` being set by registration helpers.
- Study notes: This is one of the few files here where runtime side effects matter beyond clock registration; the MD1 setup comment is operationally important.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-infracfg.c`
- Purpose: MT6795 infra-domain driver exposing CPU muxes, infra gates, and reset lines from `infracfg`.
- Important symbols/config: `cpu_muxes[]` selects CA53 cluster sources; `infra_gates[]` gates infra consumers; `clk_rst_desc` maps sparse reset IDs to bank/bit positions using `infra_ao_idx_map`.
- Dependencies/integration: Uses `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`, and `reset.h`; IDs come from both clock and reset DT bindings. Probe maps registers, registers reset controller, gates, cpumuxes, then publishes an OF provider.
- Risks: Parent names like `"cpum_ck"` and `"mem_sel"` must exist in other providers; missing upstream clocks will defer or fail consumers. Reset mapping is sparse, so wrong index values would break unrelated reset consumers.
- Study notes: Good file for understanding MTK reset-controller integration alongside clocks; unlike simple gate-only drivers, it combines both services.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mfg.c`
- Purpose: Minimal MT6795 GPU/mfg clock gate driver.
- Important symbols/config: `mfg_cg_regs` defines a simple set/clear/status register bank; `mfg_clks[]` exposes `baxi`, `bmem`, `bg3d`, and `b26m`.
- Dependencies/integration: Packaged as `mtk_clk_desc` and served through `mtk_clk_simple_probe` for compatible `"mediatek,mt6795-mfgcfg"`.
- Risks: Entire function is parent-name dependent (`axi_mfg_in_sel`, `mem_mfg_in_sel`, `mfg_sel`); this file does not validate that upstream muxes exist.
- Study notes: Representative of the simplest MTK per-domain style: register-bank description plus `mtk_clk_desc`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mm.c`
- Purpose: MT6795 multimedia subsystem gate driver for display/MDP clocks.
- Important symbols/config: Two gate banks (`mm0_cg_regs`, `mm1_cg_regs`) and `mm_gates[]` covering SMI, MDP blocks, display engines, DSI/DPI clocks, and PWM feeds.
- Dependencies/integration: Uses platform ID table rather than OF match data for the descriptor; probe/remove are `mtk_clk_pdev_probe`/`mtk_clk_pdev_remove`.
- Risks: Parent selection mixes `mm_sel`, `pwm_sel`, `dpi0_sel`, and digital DSI names; misconfigured upstream topckgen will surface here as dead display paths.
- Study notes: Compare with MT6797 MM: same pattern, but block names and shifts evolve with SoC generation.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-pericfg.c`
- Purpose: MT6795 peripheral clock driver handling UART per-port muxes, peripheral gates, and simple reset lines.
- Important symbols/config: `peri_clks[]` gives four UART source muxes; `peri_gates[]` covers USB, PWM, MSDC, UART/I2C/SPI, IRDA, DMA; `clk_rst_desc` maps a small reset set.
- Dependencies/integration: Uses `mt6795_peri_clk_lock` for composite registration; probe sequence is reset controller, gates, composites, OF provider.
- Risks: Peripheral gates often use `"axi_sel"` as parent even when functional data rate is controlled elsewhere; this can obscure true performance dependencies. Reset map is very small and easy to misread as exhaustive when it is not.
- Study notes: This file separates functional path selection (`uart*_ck_sel`) from simple bus gating, which is a recurring MTK pattern.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-topckgen.c`
- Purpose: MT6795 top clock generator driver defining the SoC-wide fixed clocks, factor clocks, muxes, and audio dividers.
- Important symbols/config: `fixed_clks[]`, very large `top_divs[]`, `top_muxes[]`, and `top_aud_divs[]`; helper macros `TOP_MUX_GATE`/`TOP_MUX_GATE_NOSR` encode update-register semantics. Critical muxes include `axi_sel`, `mem_sel`, `ddrphycfg_sel`, `cci400_sel`; `dpi0_sel` intentionally avoids rate propagation.
- Dependencies/integration: Delivered as one `mtk_clk_desc` for compatible `"mediatek,mt6795-topckgen"`. Relies on common mux/gate/divider helpers and DT binding IDs.
- Risks: Many factors intentionally model non-physical or product-variable clocks with `DUMMY_RATE`; consumers must not treat all clock rates as meaningful. Parent arrays contain repeated placeholders like `"clk26m"`, so index meaning matters more than names alone.
- Study notes: This is the central topology file for MT6795; other MT6795 domain drivers mostly consume names introduced here.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vdecsys.c`
- Purpose: MT6795 video decoder gate driver.
- Important symbols/config: Two inverted gate banks; `vdec_clks[]` exposes decoder engine clock and LARB clock.
- Dependencies/integration: Simple `mtk_clk_desc` behind compatible `"mediatek,mt6795-vdecsys"`.
- Risks: Inverted set/clear ops (`mtk_clk_gate_ops_setclr_inv`) are hardware-specific; reusing the wrong gate ops would invert enable semantics.
- Study notes: Small but useful example of domain-local gates with different polarity from the more common set/clear gates.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-vencsys.c`
- Purpose: MT6795 video encoder/JPEG gate driver.
- Important symbols/config: `venc_clks[]` gates `larb`, `venc`, `jpgenc`, and `jpgdec` from `venc_sel`.
- Dependencies/integration: Another `mtk_clk_simple_probe` consumer using a local descriptor and inverted gate ops.
- Risks: All four gates share the same parent, so upstream `venc_sel` errors affect the entire block.
- Study notes: Mirrors `vdecsys` structurally; compare the register layout and parent use.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-img.c`
- Purpose: MT6797 image subsystem gate driver.
- Important symbols/config: `img_clks[]` covers `fdvt`, `dpe`, `dip`, and `larb6`, all clocked from `mm_sel`.
- Dependencies/integration: Standard simple descriptor matched on `"mediatek,mt6797-imgsys"`.
- Risks: Very small domain file, so any missing block likely lives elsewhere; do not assume this is the full imaging clock topology.
- Study notes: Illustrates the old MT6797 split where MM and IMG are separate providers.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-mm.c`
- Purpose: MT6797 multimedia/display gate provider.
- Important symbols/config: Two gate banks and a broad `mm_clks[]` set covering MDP, OVL, RDMA/WDMA, DSI/DPI, LARBs, and a few routing/interface clocks.
- Dependencies/integration: Uses platform ID table plus `mtk_clk_pdev_probe`; parents include `mm_sel`, `dpi0_sel`, `mjc_sel`, and `clk26m`.
- Risks: Some later entries are not grouped numerically by shift order, so register/bit auditing must use the actual macro arguments, not visual order.
- Study notes: Compare against MT6795 MM for naming differences like `CCORR`, `DITHER`, `DSC`, and separate interface clocks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-vdec.c`
- Purpose: MT6797 video decoder gate driver.
- Important symbols/config: Two register banks; `vdec_clks[]` includes `cken_eng`, `active`, `cken`, and `larb1_cken`.
- Dependencies/integration: Exposed through `mtk_clk_simple_probe` with compatible `"mediatek,mt6797-vdecsys"`.
- Risks: The separate `active` and `cken` gates suggest finer-grained hardware sequencing; clients that only reason about one logical clock may miss dependencies.
- Study notes: Slightly richer than the MT6795 vdec file because it models multiple decoder-local enables.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-venc.c`
- Purpose: MT6797 video encoder gate driver.
- Important symbols/config: `venc_clks[]` exports four simple gates; first is parented by `mm_sel`, others by `venc_sel`.
- Dependencies/integration: Simple OF-matched provider.
- Risks: Mixed parentage inside one register bank means not all gates share the same frequency domain.
- Study notes: Useful contrast with MT6795 where all venc gates used `venc_sel`.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797.c`
- Purpose: MT6797 main clock driver combining topckgen, infrasys, and apmixedsys in one file, plus early infracfg provider setup.
- Important symbols/config: `top_fixed_divs`, extensive parent arrays, `top_muxes`, `infra_clks`, `infra_fixed_divs`, `plls`; early infra registration is handled by `CLK_OF_DECLARE_DRIVER(mtk_infra, ...)` with a persistent `infra_clk_data` and placeholder `ERR_PTR(-EPROBE_DEFER)` entries.
- Dependencies/integration: Uses OF match dispatch in `clk_mt6797_probe()` to select `mtk_topckgen_init`, `mtk_infrasys_init`, or `mtk_apmixedsys_init`. Relies heavily on common MTK helpers and `dt-bindings/clock/mt6797-clk.h`.
- Risks: The early/late infracfg dual registration path is subtle; mishandling `infra_clk_data` or provider replacement could break early boot consumers. Some critical clocks are explicitly flagged, but `mtk_topckgen_init()` does not check registration return values.
- Study notes: This is the most structurally interesting file in the set because it mixes early boot provider declaration with normal platform probing.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-apmixedsys.c`
- Purpose: MT7622 PLL/root clock driver for `apmixedsys`, including a critical gate for main core enable.
- Important symbols/config: `plls[]` use `PLL_xtal`/`PLL` with `parent_name = "clkxtal"`; `apmixed_clks[]` defines `main_core_en` as critical using `mtk_clk_gate_ops_no_setclr_inv`.
- Dependencies/integration: Probe maps registers, allocates clk data with `mtk_devm_alloc_clk_data`, registers PLLs and gates, then publishes the OF provider.
- Risks: Cleanup assumes helper functions set driver data; no explicit `mtk_free_clk_data()` because devm allocation is used. The critical main-core gate means a wrong polarity here is catastrophic.
- Study notes: Clean example of newer MTK style using devm clock-data allocation and explicit unregister paths.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-aud.c`
- Purpose: MT7622 audio subsystem gate driver, with child-device population after clock-provider registration.
- Important symbols/config: Four gate-register groups (`audio0`..`audio3`) and `audio_clks[]` spanning AFE, HDMI/SPDIF/APLL, I2S, ASRC, buffer, DAI, and memory ASRC blocks.
- Dependencies/integration: Uses `mtk_clk_simple_probe`, then `devm_of_platform_populate()` to instantiate child devices under the audio node. Parents such as `a1sys_hp_sel`, `asm_h_sel`, and `apll1_ck_sel` come from topckgen.
- Risks: Failure after simple probe requires explicit rollback; the file handles this. Child population makes this more than a passive provider and couples it to DT subnode layout.
- Study notes: The only file here that explicitly populates OF children, which matters for audio sub-block bring-up.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-eth.c`
- Purpose: MT7622 Ethernet and SGMII gate/reset driver.
- Important symbols/config: Separate gate arrays for `ethsys` and `sgmiisys`; `clk_rst_desc` provides a simple reset bank at `0x34`.
- Dependencies/integration: Compatible string selects either `eth_desc` or `sgmii_desc` through `mtk_clk_simple_probe`; parents include `eth_sel`, `eth_500m`, `txclk_src_pre`, and USB-derived SGMII clocks.
- Risks: Shared reset description only attaches to `eth_desc`, not `sgmii_desc`; consumers must bind the right compatible for reset access.
- Study notes: Shows the common MTK pattern of one driver serving multiple related clock domains via multiple `of_match` entries.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-hif.c`
- Purpose: MT7622 HIF driver for SSUSB, PCIe, and SATA-related clocks plus resets.
- Important symbols/config: `ssusb_clks[]` and `pcie_clks[]` live in separate descriptors, both with the same simple reset-bank description.
- Dependencies/integration: Simple-provider driver with two compatible strings. Parents are a mix of top-generated fixed clocks (`to_u2_phy`, `p0_1mhz`) and selected buses (`axi_sel`, `hif_sel`).
- Risks: Register layouts for PCIe and SSUSB are both defined as offset `0x30`; correctness depends on each compatible mapping a different MMIO region, not a shared block.
- Study notes: Parent names reveal how topckgen fixed clocks are turned into domain-local enables for PHY/MAC paths.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622-infracfg.c`
- Purpose: MT7622 infra controller driver with one CPU mux, a handful of infra gates, and simple reset support.
- Important symbols/config: `cpu_muxes[]` exposes `infra_mux1_sel`; `infra_clks[]` includes debug, TRNG, audio, IRRX, APXGPT, PMIC; reset bank at `0x30`.
- Dependencies/integration: Probe order is reset controller, gates, cpumuxes, provider. Uses `clk-cpumux.h` and `reset.h`.
- Risks: Small gate coverage may tempt overgeneralization; most infra functionality is elsewhere in MT7622 clock files.
- Study notes: Read together with `clk-mt7622.c`, which defines most upstream sources used here.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7622.c`
- Purpose: Main MT7622 topckgen/pericfg driver defining most muxes, fixed roots, factors, adjustable dividers, top gates, peri gates, and one peribus mux.
- Important symbols/config: Large sets `top_fixed_clks`, `top_divs`, `top_clks`, `top_adj_divs`, `peri_clks`, `top_muxes`, `peri_muxes`; descriptors `topck_desc` and `peri_desc` share `mt7622_clk_lock` and the peripheral descriptor also carries a reset description.
- Dependencies/integration: Served by `mtk_clk_simple_probe` on `"mediatek,mt7622-topckgen"` and `"mediatek,mt7622-pericfg"`. Depends on earlier PLL provider from `clk-mt7622-apmixedsys.c`.
- Risks: A few muxes use surprising parent arrays (`CLK_TOP_MSDC50_0_SEL` uses `uart_parents` in the visible code), which could be intentional reuse or a bug; worth cross-checking if behavior matters. Many clocks are modeled as factors over other generated names, so naming consistency is critical.
- Study notes: This file is the central frequency-plan definition for MT7622; the other MT7622 domain files mostly only gate or mux these outputs.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629-eth.c`
- Purpose: MT7629 Ethernet/SGMII clock provider with separate init callbacks instead of a static descriptor.
- Important symbols/config: `eth_clks[]`; `sgmii_clks[2][4]` for two SGMII instances; `clk_mt7629_ethsys_init()` registers resets, while `clk_mt7629_sgmiisys_init()` uses a static `id++` to choose the SGMII gate table.
- Dependencies/integration: Dispatch happens through function pointers stored in `of_match_clk_mt7629_eth[]`; uses `builtin_platform_driver`.
- Risks: The static `id` in `clk_mt7629_sgmiisys_init()` makes behavior probe-order dependent. If platform devices probe in unexpected order or are reprobed, the wrong clock names/table can be assigned.
- Study notes: This is the clearest visible probe-order hazard in the set.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629-hif.c`
- Purpose: MT7629 PCIe/SSUSB HIF gate and reset driver.
- Important symbols/config: `ssusb_clks[]` and `pcie_clks[]` resemble MT7622, but parents are renamed to top-derived intermediate clocks such as `to_usb3_mcu`, `from_top_ahb`, and `from_top_axi`.
- Dependencies/integration: `mtk_clk_simple_probe` with descriptors attached per compatible string.
- Risks: Module description says `"MT2701 HIF clocks driver"`, which is visibly inconsistent and could confuse grep-based maintenance or diagnostics.
- Study notes: Compare parent names with `clk-mt7629.c` factors to understand how topckgen exports HIF-specific derived feeds.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7629.c`
- Purpose: MT7629 main clock driver covering apmixed, infra, topckgen, and pericfg with per-compatible init functions.
- Important symbols/config: Defines PLLs, apmixed gate `main_core_en`, infra gates, top fixed clocks/factors, top/peri muxes, and peripheral gates. `mtk_topckgen_init()` and `mtk_apmixedsys_init()` explicitly `clk_prepare_enable()` critical clocks after registration.
- Dependencies/integration: `clk_mt7629_probe()` dispatches to subsystem-specific init callbacks using `of_device_get_match_data`. Depends on `clk-pll.h`, `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`.
- Risks: Explicit enables of `CLK_TOP_AXI_SEL`, `CLK_TOP_MEM_SEL`, `CLK_TOP_DDRPHYCFG_SEL`, `CLK_APMIXED_ARMPLL`, and `CLK_APMIXED_MAIN_CORE_EN` are side effects not mirrored by unregister paths. Some parent arrays are reused in places that merit audit (`msdc50_0_sel` uses `uart_parents` in visible code).
- Study notes: This file mixes pure provider setup with policy decisions about which clocks must be prepared during init.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-apmixed.c`
- Purpose: MT7981 PLL provider for `apmixedsys`.
- Important symbols/config: `plls[]` defines eight PLLs with 32-bit PCW fields and `clkxtal` parent; no gates or muxes are defined here.
- Dependencies/integration: Probe allocates clock data sized to `ARRAY_SIZE(plls)`, registers PLLs, and adds an OF provider via a builtin platform driver.
- Risks: On provider-registration failure the file frees clk data but does not explicitly unregister PLLs first because registration is not checked for errors; this assumes `mtk_clk_register_plls()` cannot partially succeed in a problematic way here.
- Study notes: Newer router SoCs split root PLLs cleanly from topckgen/infracfg.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-eth.c`
- Purpose: MT7981 Ethernet/SGMII gate provider.
- Important symbols/config: Uses hand-written `struct mtk_gate` initializers instead of `GATE_MTK` macros; separate descriptors for `ethsys`, `sgmiisys_0`, and `sgmiisys_1`.
- Dependencies/integration: Simple probe/remove; parents include top-generated names like `usb_tx250m`, `netsys_2x`, `sgm_325m`, and `netsys_wed_mcu`.
- Risks: Custom initializers are easy to diverge from helper macro conventions; maintenance must verify fields like `.ops` and `.regs` stay consistent.
- Study notes: Good example of the same clock framework used without the macro wrappers.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-infracfg.c`
- Purpose: MT7981 infra clock driver with one factor divider, module-local muxes, and three gate banks.
- Important symbols/config: `infra_divs[]` creates `infra_66m_mck`; `infra_muxes[]` select UART/SPI/PWM/PCIe sources; `infra_clks[]` gates timer, PWM, audio, DMA, NFI, MSDC, USB, and PCIe paths.
- Dependencies/integration: All collected in `infracfg_desc` and exposed through `mtk_clk_simple_probe`; relies on topckgen-exported names such as `sysaxi_sel`, `csw_f26m_sel`, `u2u3_sys`.
- Risks: A few parent strings vary subtly (`csw_f26m` vs `csw_f26m_sel`, `sysaxi` vs `sysaxi_sel`), so naming consistency across providers is important.
- Study notes: This file shows the newer MT79xx pattern where infracfg itself owns several secondary muxes rather than only gates.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7981-topckgen.c`
- Purpose: MT7981 top clock generator defining a large factor tree, mux fabric, and an audio divider composite.
- Important symbols/config: `top_divs[]` is the main derived-frequency catalog; `top_muxes[]` use `MUX_GATE_CLR_SET_UPD` and mark several clocks critical (`csw_f26m_sel`, `dramc_sel`, `dramc_md32_sel`, `sysaxi_sel`, `sysapb_sel`, `sgm_reg_sel`); `top_aud_divs[]` adds `aud_i2s_m`.
- Dependencies/integration: Provided via `topck_desc` with shared spinlock. Many downstream drivers consume exact names from this file.
- Risks: This topology is dense and purely name-linked; clock consumers in infracfg/eth assume exact symbol naming. Some muxes disable rate propagation while others do not, so parent-rate effects are not uniform.
- Study notes: For MT7981, this is the file to study before reading infracfg or eth because almost every parent name originates here.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-apmixed.c`
- Purpose: MT7986 `apmixedsys` PLL provider.
- Important symbols/config: Eight PLLs, all 32-bit PCW, with `clkxtal` parent; `armpll` is marked `PLL_AO`.
- Dependencies/integration: Builtin platform driver; probe allocates clock data, registers PLLs, and adds the provider.
- Risks: Similar to MT7981, visible code does not unregister PLLs on provider-registration failure.
- Study notes: Structurally almost identical to MT7981 apmixed, differing mainly in register offsets and enable masks.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-eth.c`
- Purpose: MT7986 Ethernet/SGMII gate provider.
- Important symbols/config: `eth_clks[]` includes FE, GP1/GP2, and two WED/WOCPU gates; separate `sgmii0_clks[]` and `sgmii1_clks[]` use `top_xtal` as parent for all visible lanes.
- Dependencies/integration: Simple descriptors per compatible string; no reset support in this file.
- Risks: Parent names end in `_sel` here (`netsys_2x_sel`, `netsys_mcu_sel`) unlike some other generations that gate post-factor names; cross-file confusion is easy.
- Study notes: Small, clean consumer of the topckgen naming scheme.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-infracfg.c`
- Purpose: MT7986 infra controller driver with one fixed divider, module muxes, and gate banks.
- Important symbols/config: `infra_divs[]` makes `infra_sysaxi_d2`; `infra_muxes[]` select UART/SPI/PWM/PCIe sources; `infra_clks[]` gates DMA, EIP97, audio, SEJ/TRNG, NFI/SPI, MSDC, USB, and PCIe clocks.
- Dependencies/integration: Exposed through `infra_desc` and `mtk_clk_simple_probe`; depends on top-level clocks like `sysaxi_sel`, `eip_b_sel`, `u2u3_sys_sel`.
- Risks: Parent naming flips between selected clocks and factored clocks (`i2c_sel` vs `infra_sysaxi_d2`); follow the exact string, not the domain name. No reset descriptor here unlike MT7988.
- Study notes: Compare against MT7981 infracfg to see how MT7986 adds crypto and richer USB/MSDC routing.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7986-topckgen.c`
- Purpose: MT7986 top clock generator defining fixed roots, factor tree, and major muxes.
- Important symbols/config: `top_fixed_clks[]` introduces `top_xtal` and `top_jtag`; `top_divs[]` derive MPLL/MMPLL/NET/WEDMCU/APLL clocks; `top_muxes[]` define NFI/SPI/UART/PWM/I2C/eMMC/system/network/audio/USB selections, marking several clocks critical.
- Dependencies/integration: Served through `topck_desc` with `mt7986_clk_lock`; downstream infracfg/eth drivers rely on these names.
- Risks: Some mux parent arrays contain both raw PLL names and factored names; choosing the wrong abstraction level during modification can create duplicate or inconsistent rates.
- Study notes: This is the authoritative naming source for MT7986 “*_sel” clocks referenced by the other MT7986 files.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-apmixed.c`
- Purpose: MT7988 PLL/root clock provider with richer PLL metadata, including PCW change register/bit and tuner controls.
- Important symbols/config: Local `PLL()` macro fills `.pcw_chg_reg`, `.pcw_chg_bit`, tuner fields, and uses explicit reset-bar bit numbers; `plls[]` includes network, MM, APLL2, CPU, USXGMII, and MSDC PLLs.
- Dependencies/integration: Probe checks `mtk_clk_register_plls()` return value before adding the provider and unregisters on failure, which is stricter than some older files.
- Risks: Hardware programming details are more complex here; wrong `pcw_chg` or tuner metadata would affect dynamic reprogramming, not just initial registration.
- Study notes: This is the most detailed PLL description style in the set and likely reflects newer common-clock capabilities.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-eth.c`
- Purpose: MT7988 Ethernet-family provider covering `ethsys`, two SGMII domains, and `ethwarp`, with reset support for the warp block.
- Important symbols/config: `ethdma_clks[]` gates XGP/FE/ESW/crypto paths; `sgmii0_clks[]` and `sgmii1_clks[]` are minimal TX/RX gates; `ethwarp_clks[]` exposes three WOCPU gates; `ethwarp_rst_desc` maps `MT7988_ETHWARP_RST_SWITCH`.
- Dependencies/integration: One driver serves four compatibles via per-node `mtk_clk_desc` data and `mtk_clk_simple_probe`.
- Risks: Parent clocks mix raw `top_xtal` with selected top-level clocks like `netsys_2x_sel` and `eip197_sel`; if topckgen naming changes, this file breaks at runtime. Reset coverage is only for `ethwarp`.
- Study notes: Unlike older MT76xx ETH drivers, this one models multiple Ethernet-adjacent blocks, not just FE/SGMII.

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-infracfg.c`
- Purpose: MT7988 infracfg driver with many local muxes, four gate banks, and a set/clear reset controller.
- Important symbols/config: `infra_muxes[]` covers UART/SPI/PWM and four PCIe TL mux outputs; `infra_clks[]` is large and split into `INFRA0`..`INFRA3`; `infra_rst_desc` maps reset bits using `MT7988_INFRA_RST*_SET_OFFSET` and sparse `infra_idx_map`.
- Dependencies/integration: Exported through `infra_desc` using `mtk_clk_simple_probe`; critical gates are flagged for DRAMC, debug ACK, NFI HCK, SPI0 HCK, RTC, USB frame counters, etc.
- Risks: Some parent strings chain through other infra clocks, e.g. `infra_pcie_peri_ck_26m_ck_p2` uses another gated clock as parent; ordering and enable dependency matter. The PCIe clock tree is especially mux-heavy and easy to misread.
- Study notes: This is the richest infracfg file in the set; study it alongside the MT7988 topckgen file to reconstruct the full peripheral routing graph.
