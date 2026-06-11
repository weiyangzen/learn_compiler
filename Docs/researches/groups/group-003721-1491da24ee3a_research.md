## `sources/bpf-next/include/dt-bindings/clock/aspeed,ast2700-scu.h`
Purpose: DT ABI for AST2700 SCU clock IDs, split into `SOC0` and `SOC1` namespaces. Important symbols: `SCU0_CLK_*`/`SCU1_CLK_*` source clocks, `SCU0_CLK_GATE_*`/`SCU1_CLK_GATE_*` gate IDs, and selector-like IDs such as `SCU0_CLK_U2PHY_REFCLKSRC`, `SCU0_CLK_AHBMUX`, `SCU1_CLK_I3C`. Dependencies/integration: consumed by AST2700 clock-controller DT nodes and drivers that index clocks by these exact integers. Risks/study notes: there is an explicit alias (`SCU0_CLK_UART` and `SCU0_CLK_UART_DIV13` both `3`), numbering is domain-local rather than global, and there is no count sentinel, so callers must match the correct SCU block.

## `sources/bpf-next/include/dt-bindings/clock/aspeed-clock.h`
Purpose: generic Aspeed DT clock/reset ID header for older SoCs. Important symbols: `ASPEED_CLK_GATE_*` gate IDs, derived/root clocks like `ASPEED_CLK_HPLL`, `ASPEED_CLK_AHB`, `ASPEED_CLK_UART`, and reset IDs `ASPEED_RESET_*`. Dependencies/integration: used by DTS clock consumers and reset consumers targeting the matching Aspeed clock driver. Risks/study notes: this namespace overlaps textually with AST2600 naming but not layout; it mixes gate, clock, and reset IDs in one file without count macros, so consumers must know which ID space a phandle expects.

## `sources/bpf-next/include/dt-bindings/clock/ast2600-clock.h`
Purpose: AST2600-specific DT clock/reset ABI. Important symbols: expanded gate set (`ASPEED_CLK_GATE_*` up to I3C/FSI), core clocks (`ASPEED_CLK_HPLL`..`ASPEED_CLK_FSI`), and reset lines (`ASPEED_RESET_*`). Dependencies/integration: paired with the AST2600 SCU clock/reset driver and referenced from AST2600 DTS clock/reset specifiers. Risks/study notes: reset numbering is sparse and not parallel to clock IDs, `ASPEED_RESET_I3C` and `ASPEED_RESET_I3C_DMA` alias to `39`, and the comment says only non gate-paired resets are listed, so this is not a complete “all resets” catalog.

## `sources/bpf-next/include/dt-bindings/clock/at91.h`
Purpose: shared AT91 PMC/clock-status DT constants. Important symbols: PMC type IDs (`PMC_TYPE_*`), base clock/source IDs (`PMC_SLOW`, `PMC_MCK`, `PMC_MAIN`, etc.), SoC extensions computed from `PMC_MAIN`, PMC status bit macros like `AT91_PMC_PCKRDY(id)`, and slow-clock selectors `SCKC_*`. Dependencies/integration: used by AT91/SAMA/SAM9 DTS and PMC drivers to describe parent clocks, programmable clocks, and status bits. Risks/study notes: some IDs are expression-based rather than literal, the header conditionally defines `AT91_PMC_*` status macros, and clock-source numbering is family-extended over time.

## `sources/bpf-next/include/dt-bindings/clock/ath79-clk.h`
Purpose: minimal DT clock index list for ATH79. Important symbols: `ATH79_CLK_CPU`, `DDR`, `AHB`, `REF`, `MDIO`, and `ATH79_CLK_END`. Dependencies/integration: used by ATH79 DTS consumers and the matching clock provider to request fixed derived clocks. Risks/study notes: tiny, flat ABI with `END` as sentinel/count; any renumbering would break DTS immediately.

## `sources/bpf-next/include/dt-bindings/clock/axg-aoclkc.h`
Purpose: Always-On clock IDs for Amlogic Meson AXG AO clock controller. Important symbols: low-power peripheral gates and composites such as `CLKID_AO_REMOTE`, `AO_I2C_*`, `AO_UART*`, SAR ADC subclocks, and 32K path clocks. Dependencies/integration: consumed by AO-domain DT nodes and the AO clock driver, separate from the main AXG clock tree. Risks/study notes: numbering is compact but composite clocks expose pre/div/sel leaf IDs; consumers must distinguish gate-like endpoints from internal mux/divider nodes.

## `sources/bpf-next/include/dt-bindings/clock/axg-audio-clkc.h`
Purpose: AXG audio clock-controller DT IDs for a large audio-specific clock tree. Important symbols: front-end/back-end bus clocks (`FRDDR_*`, `TODDR_*`), TDM/SPDIF/PDM paths, master `MCLK`/`SCLK`/`LRCLK` families, selector/divider leaves, and newer blocks like `EARCRX`. Dependencies/integration: paired with the AXG audio clock driver and referenced by audio subsystem DT consumers. Risks/study notes: IDs start at `29`, implying reserved earlier slots outside this prompt; the file exposes many internal topology nodes, so use requires understanding whether a consumer expects a leaf functional clock or an internal mux/div.

## `sources/bpf-next/include/dt-bindings/clock/axg-clkc.h`
Purpose: main Meson AXG clock tree ID catalog. Important symbols: PLL roots, `FCLK_DIV*`, peripheral gates, SD/eMMC composites, PCIe clocks, video/vpu/vapb chains, and measurement clocks. Dependencies/integration: used by the AXG top-level clock provider and DTS `clocks = <&clkc ID>` consumers. Risks/study notes: large mixed namespace of roots, gates, muxes, dividers, and video subclocks with no count macro; video clock paths are especially hierarchical and easy to misuse.

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec6-clkctrl.h`
Purpose: ARTPEC-6 clock controller indices. Important symbols: CPU, NAND, Ethernet, DMA, SD, I2S, UART, I2C, SPI, timers, and `ARTPEC6_CLK_NUMCLOCKS`. Dependencies/integration: simple integer ABI for the ARTPEC-6 clock driver and DTS consumers. Risks/study notes: flat namespace with an explicit count sentinel; unlike newer ARTPEC headers it does not model internal CMU structure.

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec8-clk.h`
Purpose: ARTPEC-8 DT binding constants organized by CMU block. Important symbols: `CMU_CMU` shared PLL/distribution outputs, per-domain `MOUT`/`DOUT` clocks, and `GOUT` gate endpoints for `CPUCL`, `FSYS`, `IMEM`, and `PERI`. Dependencies/integration: consumed by per-CMU clock-controller nodes; numbering is local to each CMU subsection rather than global across the file. Risks/study notes: repeated small integer ranges across CMUs mean the section context matters, and names encode hardware topology (`MOUT`/`DOUT`/`GOUT`) rather than just consumer-facing clocks.

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec9-clk.h`
Purpose: ARTPEC-9 clock-controller ABI, again partitioned by CMU block. Important symbols: updated shared CMU distribution, split `FSYS0`/`FSYS1`, dual-PLL `CPUCL`, `IMEM` CA5 clocks, and `PERI` I3C/UART/SPI gates. Dependencies/integration: used by ARTPEC-9 DTS clock-controller subnodes with per-domain ID spaces. Risks/study notes: very similar structure to ARTPEC-8 but not numerically compatible; repeated local numbering and long `GOUT_*_IPCLKPORT_*` names imply a close mapping to hardware register fanout.

## `sources/bpf-next/include/dt-bindings/clock/bcm-cygnus.h`
Purpose: Broadcom Cygnus DT clock channel IDs for multiple PLL blocks. Important symbols: separate namespaces for `GENPLL`, `LCPLL0`, `MIPIPLL`, `ASIU`, and `AUDIOPLL`. Dependencies/integration: used by the Broadcom clock driver where each PLL/provider exports channel IDs relative to its own block. Risks/study notes: several namespaces restart at `0`, so the provider phandle selects the namespace; many `*_UNUSED` channels are ABI-reserved and should not be repurposed.

## `sources/bpf-next/include/dt-bindings/clock/bcm-ns2.h`
Purpose: Broadcom NS2 PLL channel ID header. Important symbols: `GENPLL_SCR`, `GENPLL_SW`, `LCPLL_DDR`, and `LCPLL_PORTS` channel sets. Dependencies/integration: DT consumers reference these IDs against the correct PLL provider node. Risks/study notes: local numbering resets per PLL block and several channels are marked unused, preserving hardware lane positions rather than presenting a dense logical clock list.

## `sources/bpf-next/include/dt-bindings/clock/bcm-nsp.h`
Purpose: Broadcom NSP clock channel IDs for `GENPLL` and `LCPLL0`. Important symbols: `BCM_NSP_GENPLL_*` network/storage clocks and `BCM_NSP_LCPLL0_*` PHY/SDIO/DDR clocks. Dependencies/integration: used with per-provider phandles in the NSP clock framework. Risks/study notes: extremely small file, but namespaces still restart at zero; consumers must bind to the right provider block.

## `sources/bpf-next/include/dt-bindings/clock/bcm-sr.h`
Purpose: Broadcom Stingray clock/PLL channel ID definitions across many PLL blocks. Important symbols: `GENPLL0..6`, `LCPLL0/1/PCIE`, and `EMEMPLL0..2` channel lists. Dependencies/integration: used by Stingray DT and the corresponding clock driver, with one ID namespace per PLL provider. Risks/study notes: comments document intended functional groups, but the same base indices recur for each PLL; stability depends on keeping reserved channel positions, including repeated “EMEM0” comment text.

## `sources/bpf-next/include/dt-bindings/clock/bcm21664.h`
Purpose: BCM21664 CCU DT ABI, including compatible strings and per-CCU clock IDs. Important symbols: `*_DT_*_CCU_COMPAT` strings, root/aon/master/slave clock IDs, and `*_CLOCK_COUNT` constants. Dependencies/integration: DT nodes use the compat strings, and consumers use the per-CCU ID spaces. Risks/study notes: this file mixes string ABI and numeric ABI; each CCU has its own count and namespace, so IDs are not interchangeable across providers.

## `sources/bpf-next/include/dt-bindings/clock/bcm281xx.h`
Purpose: BCM281xx family CCU binding constants. Important symbols: family-wide CCU compatible strings, per-CCU clock IDs for root/aon/hub/master/slave, and `*_CLOCK_COUNT` sentinels. Dependencies/integration: used both to identify CCU nodes and to index clocks exported by each CCU. Risks/study notes: comments explain the legacy `bcm11351` compatible naming; like BCM21664, each CCU is a separate namespace.

## `sources/bpf-next/include/dt-bindings/clock/bcm2835-aux.h`
Purpose: BCM2835 auxiliary peripheral clock indices. Important symbols: `UART`, `SPI1`, `SPI2`, and `CLOCK_COUNT`. Dependencies/integration: used by the aux clock provider for the mini-UART and aux SPI blocks. Risks/study notes: minimal flat ABI; small enough that off-by-one mistakes are easy to catch.

## `sources/bpf-next/include/dt-bindings/clock/bcm2835.h`
Purpose: BCM2835/BCM2711 main clock-tree IDs. Important symbols: PLL roots/channels, many peripheral clocks (`UART`, `VPU`, `EMMC`, `PWM`, etc.), special DSI outputs, GP clocks, and `BCM2711_CLOCK_EMMC2`. Dependencies/integration: consumed by Raspberry Pi clock DT consumers and the main BCM2835 CPRMAN driver. Risks/study notes: one shared namespace spans roots, derived PLL channels, and consumer clocks; later SoC extension (`BCM2711_CLOCK_EMMC2`) appends to the ABI.

## `sources/bpf-next/include/dt-bindings/clock/bcm3368-clock.h`
Purpose: BCM3368 clock gate index list. Important symbols: MAC, TC, USB, SPI, PCM, NTP, ENET, EPHY-related IDs. Dependencies/integration: used by the BCM3368 clock driver and DTS peripherals. Risks/study notes: numbering is sparse and starts at `3`, suggesting hardware bit positions rather than dense logical indices.

## `sources/bpf-next/include/dt-bindings/clock/bcm6318-clock.h`
Purpose: BCM6318 clock/uclock IDs. Important symbols: main clocks `BCM6318_CLK_*` spanning ASB buses, CPU/DSL/SAR/PCIe, plus `BCM6318_UCLK_*` secondary “uclock” indices. Dependencies/integration: the clock driver likely exposes at least two related index spaces matching hardware blocks. Risks/study notes: sparse numbering and dual namespaces mean consumers must choose the correct API path; IDs are not sequential counts.

## `sources/bpf-next/include/dt-bindings/clock/bcm63268-clock.h`
Purpose: BCM63268 main and timer/test clock IDs. Important symbols: `BCM63268_CLK_*` functional clocks and `BCM63268_TCLK_*` timer/test/reference sources. Dependencies/integration: used by the BCM63268 clock controller driver to resolve both standard gates and special timing clocks. Risks/study notes: two namespaces in one file, both sparse; `TCLK` values are not continuations of `CLK` values.

## `sources/bpf-next/include/dt-bindings/clock/bcm6328-clock.h`
Purpose: BCM6328 functional clock indices. Important symbols: PHYMIPS, ADSL blocks, MIPS core, SAR, PCM, USB, HSSPI, PCIe, Roboswitch. Dependencies/integration: simple clock-ID ABI for the matching Broadcom BCM63xx driver. Risks/study notes: sparse, bit-position-like numbering is absent here, so this file is denser than some siblings.

## `sources/bpf-next/include/dt-bindings/clock/bcm6358-clock.h`
Purpose: BCM6358 clock indices. Important symbols: ENET, ADSLPHY, PCM, SPI, USB, SAR, EMUSB, ENET0/1, USBSU, EPHY. Dependencies/integration: used by BCM6358 clock consumers in DTS. Risks/study notes: numbering is sparse and likely follows register layout rather than a logical grouping.

## `sources/bpf-next/include/dt-bindings/clock/bcm6362-clock.h`
Purpose: BCM6362 functional clock IDs. Important symbols: ADSL, MIPS, WLAN OCP, switch packet paths, SAR, USB, IPSEC, SPI/HSSPI, PCIe, FAP, PHYMIPS, NAND. Dependencies/integration: consumed by the BCM6362 clock driver and DTS devices. Risks/study notes: sparse numbering; names reflect mixed fabric and peripheral gates.

## `sources/bpf-next/include/dt-bindings/clock/bcm6368-clock.h`
Purpose: BCM6368 clock index list. Important symbols: VDSL/QPROC/AFE/bonding, packet paths, SPI/USB/SAR/UTOPIA/PCM/NAND/IPSEC. Dependencies/integration: standard DT binding header for the BCM6368 clock driver. Risks/study notes: sparse numbering and networking/DSL-specific terminology matter when mapping peripherals.

## `sources/bpf-next/include/dt-bindings/clock/berlin2.h`
Purpose: Berlin2/BG2/BG2CD clock tree IDs. Important symbols: system/core/media/peripheral clocks, graphics/video/audio paths, SDIO inputs, Ethernet, SATA, USB, and `TWD`. Dependencies/integration: flat clock ID ABI for the Berlin clock driver. Risks/study notes: no include guard in the visible snippet; IDs are dense and global, so collisions with similar Berlin headers would matter if included together.

## `sources/bpf-next/include/dt-bindings/clock/berlin2q.h`
Purpose: Berlin2Q clock tree IDs. Important symbols: similar flat set for system/media/peripheral/USB/PCIe/CPU domains. Dependencies/integration: used by Berlin2Q DTS and clock provider. Risks/study notes: looks structurally similar to `berlin2.h` but with different numbering and inventory; consumers must not treat the two SoCs as compatible at the ID level.

## `sources/bpf-next/include/dt-bindings/clock/bm1880-clock.h`
Purpose: Bitmain BM1880 clock-controller ABI. Important symbols: PLL roots, bus clocks, peripheral clocks, multiple divider/mux nodes, and `BM1880_NR_CLKS`. Dependencies/integration: this header exposes both top-level functional clocks and internal intermediate clocks to the BM1880 clock driver and DTS. Risks/study notes: large flat namespace with many internal dividers/muxes; `NR_CLKS` is the only explicit size marker.

## `sources/bpf-next/include/dt-bindings/clock/boston-clock.h`
Purpose: tiny Boston platform clock ID header. Important symbols: `INPUT`, `SYS`, `CPU`. Dependencies/integration: used by a simple clock provider with three exported clocks. Risks/study notes: minimal ABI; likely easy to audit.

## `sources/bpf-next/include/dt-bindings/clock/cirrus,cs2000-cp.h`
Purpose: CS2000-CP auxiliary output ID definitions. Important symbols: `REF_CLK`, `CLK_IN`, `CLK_OUT`, `PLL_LOCK`. Dependencies/integration: used by DT consumers of the CS2000 clock generator, likely to expose optional auxiliary outputs/status. Risks/study notes: this is not a large clock tree, but a small multi-output device; `PLL_LOCK` is status-like rather than a conventional frequency output.

## `sources/bpf-next/include/dt-bindings/clock/cirrus,ep9301-syscon.h`
Purpose: EP93xx syscon clock ID catalog. Important symbols: PLLs, core bus clocks, UART/SPI/PWM/USB, many `M2M*` and `M2P*` clocks, UART instances, ADC enable, keypad, video, and I2S clocks. Dependencies/integration: used with the EP93xx syscon/clock driver and DT consumers. Risks/study notes: one namespace mixes root clocks, peripheral clocks, and enable-style IDs like `EP93XX_CLK_ADC_EN`.

## `sources/bpf-next/include/dt-bindings/clock/cix,sky1.h`
Purpose: very large DT clock ID list for CIX SKY1. Important symbols: CPU/DSU clusters, CSI/DP/DPU/NPU/VPU/ISP, audio, GMAC/USB/PCIe, DDR, sensor hub, FCH peripheral clocks, and PLL outputs. Dependencies/integration: flat ABI for a large multi-domain clock controller; DTS peripherals select clocks by these global IDs. Risks/study notes: extremely broad namespace with no count macro, skipped ID range comment (`267~271`), and many near-duplicate names; careful domain mapping is required.

## `sources/bpf-next/include/dt-bindings/clock/clps711x-clock.h`
Purpose: CLPS711X clock ID list. Important symbols: dummy, CPU, bus, PLL, timers, PWM, SPI, UART, tick, and `CLK_MAX`. Dependencies/integration: used by the CLPS711X clock framework and DTS consumers. Risks/study notes: `CLK_DUMMY` suggests placeholder handling; `CLK_MAX` acts as a size limit.

## `sources/bpf-next/include/dt-bindings/clock/cortina,gemini-clock.h`
Purpose: Gemini clock/gate DT ABI. Important symbols: primary clocks (`RTC`, `AHB`, `APB`, `CPU`, `PCI`, `TVC`, `UART`) plus 13 gate IDs and `GEMINI_NUM_CLKS`. Dependencies/integration: used by the Gemini clock driver; `GEMINI_CLK_GATES` marks the first gate ID. Risks/study notes: gate IDs are part of the same namespace as base clocks, with `GEMINI_CLK_GATE_SECURITY` sharing the `GEMINI_CLK_GATES` value.

## `sources/bpf-next/include/dt-bindings/clock/dm814.h`
Purpose: TI DM814 clock-control register index definitions. Important symbols: base offset macros, `*_CLKCTRL_INDEX(offset)` transform, and per-module offsets for USB/UART/GPIO/I2C/GPMC/EMAC/EDMA/MMC. Dependencies/integration: DTS or driver tables use these computed indices to address TI clockctrl registers. Risks/study notes: this is register-offset-derived ABI, not symbolic clock-tree topology; separate Ethernet-local offset/index macros create a second derived namespace.

## `sources/bpf-next/include/dt-bindings/clock/dm816.h`
Purpose: TI DM816 clockctrl index header. Important symbols: offset/index macros and module indices for USB/UART/GPIO/I2C/timers/mailbox/spinbox/MMC/GPMC/MDIO/EMAC/EDMA. Dependencies/integration: same usage pattern as DM814, keyed by CM register offsets. Risks/study notes: indices are arithmetic on offsets, so correctness depends on matching the right module base; not interchangeable with DM814.

## `sources/bpf-next/include/dt-bindings/clock/dra7.h`
Purpose: very large TI DRA7 clockctrl index catalog across many PRCM domains. Important symbols: shared `DRA7_CLKCTRL_INDEX`, per-subdomain rebasing macros (`IPU`, `VPE`, `PCIE`, `GMAC`, `L4PER*`, etc.), and hundreds of module-specific `*_CLKCTRL` constants. Dependencies/integration: used by DRA7 clockctrl/sysc style drivers and DTS to reference PRCM-managed module clocks by register offset index. Risks/study notes: multiple subdomains use different local offsets, so the correct `*_INDEX` macro is part of the ABI; names map directly to register layout rather than abstract clocks.

## `sources/bpf-next/include/dt-bindings/clock/econet,en751221-scu.h`
Purpose: compact EN751221 SCU clock ID header. Important symbols: `PCIE`, `SPI`, `BUS`, `CPU`, `GSW`. Dependencies/integration: used by the EN751221 clock provider and DTS consumers. Risks/study notes: only five exported IDs, implying a coarse-grained clock API.

## `sources/bpf-next/include/dt-bindings/clock/en7523-clk.h`
Purpose: Airoha EN7523/EN7581 clock ID definitions. Important symbols: EN7523 clocks (`GSW`, `EMI`, `BUS`, `SLIC`, `SPI`, `NPU`, `CRYPTO`, `PCIE`) plus `EN7581_CLK_EMMC`. Dependencies/integration: shared header across related SoCs, likely with the provider deciding which IDs exist. Risks/study notes: mixed-SoC file means not every ID applies to every compatible.

## `sources/bpf-next/include/dt-bindings/clock/eswin,eic7700-clock.h`
Purpose: massive EIC7700 clock-controller ABI spanning PLLs, muxes, dividers, gates, and fixed-factor clocks. Important symbols: root PLL outputs, many `MUX_*`, `DIV_*`, `GATE_*`, fixed factors, and late additions like `CLK_GATE_NOC_WDREF`. Dependencies/integration: flat global namespace for the EIC7700 clock provider; DTS can reference both consumer clocks and internal topology nodes. Risks/study notes: very high surface area, mixed semantic types in one ID space, and no terminal count; review must track whether a given ID is a parent candidate, a programmable divider, or a gate leaf.

## `sources/bpf-next/include/dt-bindings/clock/exynos-audss-clk.h`
Purpose: Samsung AUDSS clock IDs for the legacy Exynos audio subsystem. Important symbols: muxes (`EXYNOS_MOUT_*`), dividers (`EXYNOS_DOUT_*`), bus and serial clocks, `ADMA`, and `EXYNOS_AUDSS_MAX_CLKS`. Dependencies/integration: used by the Exynos audss driver and DTS. Risks/study notes: small, domain-specific namespace that exposes internal mux/divider nodes alongside consumer clocks.

## `sources/bpf-next/include/dt-bindings/clock/exynos3250.h`
Purpose: Exynos3250 clock-controller DT ABI across main CMU, DMC, and ISP. Important symbols: core PLL outputs, large sets of `CLK_MOUT_*`, `CLK_DIV_*`, gate clocks, special `SCLK_*` clocks, and ISP-local clocks. Dependencies/integration: consumed by Samsung clock drivers and DTS clock specifiers. Risks/study notes: comments explicitly call the indices stable ABI; the file mixes several CMUs in one namespace and includes SoC-subblock-specific numbering, so additions only append or fill reserved gaps.

## `sources/bpf-next/include/dt-bindings/clock/exynos4.h`
Purpose: Exynos4 family clock ID definitions, including core, special `sclk`, gates, muxes, dividers, and ISP subgroup. Important symbols: base PLL/core clocks, many `CLK_SCLK_*`, gate clocks from media/peripherals, mux clocks, ppmu clocks, and Exynos4x12 ISP-specific IDs. Dependencies/integration: used by Exynos4 clock drivers and DTS. Risks/study notes: family-wide header includes model-conditional comments (“Exynos4210 only”, “Exynos4x12 only”), so not every ID is valid on every SoC even though the ABI is shared.

## `sources/bpf-next/include/dt-bindings/clock/exynos5250.h`
Purpose: Exynos5250 clock-controller ABI. Important symbols: core PLLs, `SCLK_*` outputs for display/storage/audio, wide gate-clock set, and a small mux section. Dependencies/integration: used by Exynos5250 DTS and the Samsung clock driver. Risks/study notes: global ID space mixes user-visible functional clocks and internal mux nodes; extensions are sparse (`CLK_MOUT_*` at `1024+`) to preserve established ABI layout.

## `sources/bpf-next/include/dt-bindings/clock/exynos5260-clk.h`
Purpose: Exynos5260 per-CMU clock ID catalog. Important symbols: large `TOP_*` tree, then separate sections for `EGL`, `KFC`, `MIF`, `G3D`, `AUD`, `MFC`, `GSCL`, `FSYS`, `PERI`, `DISP`, `G2D`, and `ISP`. Dependencies/integration: each CMU/provider exports its own local namespace to DTS consumers. Risks/study notes: numbering restarts within each CMU block, and many IDs encode topology (`MOUT`, `DOUT`, `CLK`, `PHYCLK`) rather than a simple peripheral list.

## `sources/bpf-next/include/dt-bindings/clock/exynos5410.h`
Purpose: compact Exynos5410 clock ID header. Important symbols: a few core PLLs, selected `SCLK_*` outputs, and a reduced gate clock list for UART/I2C/USI/TSADC/PWM/MCT/MMC/USB/SSS. Dependencies/integration: used by Exynos5410/5421-related clock support in DT. Risks/study notes: despite the comment mentioning Exynos5421, the file name and contents are 5410-oriented; coverage is much smaller than later Exynos headers.

## `sources/bpf-next/include/dt-bindings/clock/exynos5420.h`
Purpose: Exynos5420 clock-controller ABI with extensive core, `sclk`, gate, mux, and divider clocks. Important symbols: many PLL roots, display/media/storage/peripheral `SCLK`s, large gate inventory, and high-numbered mux/divider entries. Dependencies/integration: used by Exynos5420 DTS and driver code. Risks/study notes: dense mixed namespace with model-specific comments and many internal fabric clocks; careful distinction between consumer clocks and topology nodes is required.

## `sources/bpf-next/include/dt-bindings/clock/exynos5433.h`
Purpose: very large Exynos5433 clock binding spanning many CMU blocks (`TOP`, `CPIF`, `MIF`, `PERIC`, `PERIS`, `FSYS`, `G2D`, `DISP`, `AUD`, `BUS*`, `G3D`, `GSCL`, `APOLLO`, `ATLAS`, `MSCL`, `MFC`, `HEVC`, `ISP`, `CAM0`, `CAM1`, `IMEM`). Important symbols: `MOUT`/`DIV`/`GOUT`-style topology nodes per block, with many fabric, QoS, SMMU, and PPMU clocks. Dependencies/integration: per-CMU local namespaces are used by the Samsung clock driver and DTS consumers. Risks/study notes: this is register-topology-heavy rather than consumer-only; IDs restart in each CMU section, so the provider context is essential.

## `sources/bpf-next/include/dt-bindings/clock/exynos7-clk.h`
Purpose: Exynos7 clock binding split by major clock domains (`TOPC`, `TOP0`, `TOP1`, `CCORE`, `PERIC0/1`, `PERIS`, `FSYS0/1`, `MSCL`, `AUD`). Important symbols: per-domain `*_NR_CLK` counts, domain-local clocks, and a mix of bus/peripheral/PHY clocks. Dependencies/integration: each domain acts like a distinct provider/namespace. Risks/study notes: many reused short names (`PCLK_*`, `SCLK_*`) depend entirely on the section; `*_NR_CLK` gives explicit sizing.

## `sources/bpf-next/include/dt-bindings/clock/exynos7885.h`
Purpose: Exynos7885 clock-controller ABI grouped by `CMU_TOP`, `CMU_CORE`, `CMU_PERI`, and `CMU_FSYS`. Important symbols: top shared PLL outputs and their routed bus/peripheral clocks, then per-domain user muxes and gate endpoints. Dependencies/integration: used by Exynos7885 clock-controller nodes; top-level IDs differ from per-domain IDs. Risks/study notes: local numbering per CMU and heavy use of `USER` mux IDs mean the correct provider and layer matter.

## `sources/bpf-next/include/dt-bindings/clock/exynos850.h`
Purpose: Exynos850 multi-CMU clock binding. Important symbols: top shared PLL routing, then dedicated `APM`, `AUD`, `CMGP`, `CPUCL0/1`, `G3D`, `HSI`, `IS`, `MFCMSCL`, `PERI`, `CORE`, and `DPU` domains with `MOUT`/`DOUT`/`GOUT` nodes. Dependencies/integration: per-domain clock providers use these IDs in DTS. Risks/study notes: some short section names repeat (`CMU_CORE`, `CMU_PERI`) with their own local numbering; consumers need the right provider phandle, not just the right numeric ID.

## `sources/bpf-next/include/dt-bindings/clock/fsd-clk.h`
Purpose: Samsung/Tesla FSD clock binding. Important symbols: top-level CMU outputs, then domain-specific IDs for `PERIC`, `FSYS0`, `FSYS1`, `IMEM`, `MFC`, and `CAM_CSI`. Dependencies/integration: used by FSD platform clock drivers and DTS. Risks/study notes: each domain has its own numbering and the names are very hardware-register oriented (`IPCLKPORT_*`); some clocks are mux outputs and others are direct gate endpoints.

## `sources/bpf-next/include/dt-bindings/clock/fsl,qoriq-clockgen.h`
Purpose: simple QorIQ clock generator binding constants. Important symbols: `QORIQ_CLK_SYSCLK`, `CMUX`, `HWACCEL`, `FMAN`, `PLATFORM_PLL`, `CORECLK`, plus helper macro `QORIQ_CLK_PLL_DIV(x)`. Dependencies/integration: used by QorIQ clockgen DTS and driver code to decode clock specifiers and PLL divider channels. Risks/study notes: `QORIQ_CLK_PLL_DIV(x)` is part of the ABI encoding, so callers pass computed values rather than only named constants.

## `sources/bpf-next/include/dt-bindings/clock/g12a-aoclkc.h`
Purpose: AO-domain clock IDs for Meson G12A. Important symbols: AO AHB/UART/I2C/IR/SAR ADC/mailbox/M3/M4 clocks, 32K path, CEC path, and RTC osc input. Dependencies/integration: separate AO provider for low-power peripherals, distinct from main `g12a-clkc`. Risks/study notes: composite subclocks (`SEL`, `DIV`, functional output) are exposed individually; note the local numbering order puts `DIV` after `SEL` numerically.

## `sources/bpf-next/include/dt-bindings/clock/g12a-clkc.h`
Purpose: main Meson G12A clock tree ID header. Important symbols: PLLs, fixed dividers, peripheral gates, SD/eMMC clock chains, video and HDMI clock trees, CPU/DSU dynamic clocks, PCIe/NNA/MIPI clocks, and many selector/divider nodes. Dependencies/integration: used by the G12A clock controller and DTS consumers of both final and intermediate clocks. Risks/study notes: very large mixed namespace with heavy video/CPU topology detail; not all IDs are consumer endpoints, and later sections add complex CPU-cluster dynamic clock paths.

## `sources/bpf-next/include/dt-bindings/clock/google,gs101-acpm.h`
Purpose: GS101 ACPM-controlled DVFS clock domain IDs. Important symbols: `GS101_CLK_ACPM_DVFS_*` for memory, interconnect, CPU clusters, G3D, TPU, camera, MFC, display, and `BO`. Dependencies/integration: likely consumed by an ACPM/DVFS controller rather than ordinary peripheral clock clients. Risks/study notes: these are performance/policy domains, not traditional clock-tree leaf outputs.

## `sources/bpf-next/include/dt-bindings/clock/google,gs101.h`
Purpose: very large GS101 multi-CMU clock binding. Important symbols: top shared PLLs, top mux/div/gate distribution, and many per-domain sections (`APM`, `DPU`, `HSI0`, `HSI2`, `MISC`, `PERIC0`, `PERIC1`, plus top-level routes). Dependencies/integration: used by GS101 clock-controller nodes and DTS consumers; the file encodes both global top distribution and local domain internals. Risks/study notes: topology is deep and mixed with QoS/SMMU/interconnect gates, many IDs are only meaningful within a specific provider, and the file exposes internal routing rather than just end-user clocks.
