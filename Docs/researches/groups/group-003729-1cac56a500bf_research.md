## `sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-clk.h`
Purpose: flat clock-ID ABI for the SG2044 top clock controller. Important symbols: divider IDs `CLK_DIV_*` `0..56`, mux IDs `CLK_MUX_*` `57..71`, gate IDs `CLK_GATE_*` `72..142` covering AP/RP/TPU/NOC, DDR channels, timers, UART/SD/eMMC/Ethernet. Dependencies/integration: consumed by DT clock specifiers and the matching SG2044 clock driver. Risks/study: numbering is ABI-stable; mixed divider/mux/gate namespaces in one enum means any renumbering or insertion breaks DTS consumers.

## `sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-pll.h`
Purpose: PLL-only ID map for SG2044. Important symbols: `CLK_FPLL*`, `CLK_DPLL*`, `CLK_MPLL*` enumerate 17 PLL outputs. Dependencies/integration: paired with PLL driver/provider nodes, separate from the broader SG2044 clock tree. Risks/study: very small ABI surface, but consumers depend on exact order when selecting specific fabric/DDR/media PLLs.

## `sources/bpf-next/include/dt-bindings/clock/spacemit,k1-syscon.h`
Purpose: large multi-domain ID ABI for SpacemiT K1 syscon/CCU clocks and resets. Important symbols: distinct banks for APBS PLL clocks, MPMU clocks/resets, APBC clocks/resets, APMU clocks/resets, plus RCPU/APBC2 reset blocks; many `*_BUS` siblings expose functional-vs-bus clock splits. Dependencies/integration: DT consumers must know which provider bank a given ID belongs to; this header is the shared contract between DTS and K1 clock/reset drivers. Risks/study: identical macro names such as `CLK_PLL1` are reused across banks only because they live in comments-separated provider contexts, so mixing banks in bindings or driver tables is easy to get wrong.

## `sources/bpf-next/include/dt-bindings/clock/spacemit,k3-clocks.h`
Purpose: K3-generation SpacemiT clock ID catalog, broader than K1 and split by APBS/MPMU/APBC/APMU/DCIU domains. Important symbols: eight PLL roots plus many fractional/divided outputs, richer I2S sysclk selection/divider IDs, expanded UART/PWM/SPI/I2S/CAN APBC clocks, and APMU display/PCIe/EMAC/camera domains. Dependencies/integration: DT nodes must bind to the correct provider domain; names encode ownership such as `CLK_APBC_*` and `CLK_APMU_*`. Risks/study: flat numeric ranges restart per domain, so provider identity is part of the ABI; study the strong naming convention because it is the only guard against cross-domain misuse.

## `sources/bpf-next/include/dt-bindings/clock/sprd,sc9860-clk.h`
Purpose: Spreadtrum SC9860 clock IDs across PMU gates, PLL outputs, AP clocks, AON prediv clocks, and multiple gate banks. Important symbols: `*_NUM` macros delimit each bank, and several families expose both root PLLs and common divided outputs like `CLK_TWPLL_*`/`CLK_RPLL*_*`. Dependencies/integration: used by multiple clock-controller instances in DT, each expecting a specific bank’s numbering. Risks/study: names like `CLK_GPU` appear in multiple SoC headers but not multiple banks here; the bank-specific `*_NUM` markers are important for array sizing and validation.

## `sources/bpf-next/include/dt-bindings/clock/sprd,sc9863a-clk.h`
Purpose: Unisoc SC9863A binding constants for PMU, analog PHY groups, AP/AON clocks, and gate banks. Important symbols: analog PHY groups are split into separate logical providers (`G1`, `G4`, `G5`, `G7`), and the main digital side uses `CLK_AP_CLK_NUM`, `CLK_AON_CLK_NUM`, and gate-count macros. Dependencies/integration: DTS must reference the correct provider node for each analog or digital block. Risks/study: provider-local numbering restarts from zero repeatedly; mis-associating a consumer with the wrong provider is the main integration hazard.

## `sources/bpf-next/include/dt-bindings/clock/sprd,ums512-clk.h`
Purpose: UMS512 clock ABI spanning PMU gates, several analog PHY groups, AP/AP-AHB/AON/MM/GPU/AUDCP/APCPU-sec domains. Important symbols: extensive `CLK_*_NUM` terminators, distinct gate banks for AON/MM/AUDCP, and separate GPU functional/enable pairs. Dependencies/integration: each bank corresponds to a different clock/reset provider block in DT and driver code. Risks/study: this header is dense but systematic; study it by provider, not globally, because the same numeric IDs are reused per bank.

## `sources/bpf-next/include/dt-bindings/clock/st,stm32mp21-rcc.h`
Purpose: STM32MP21 RCC clock IDs for oscillators, PLLs, APB dividers, flexgen outputs, bus clocks, kernel clocks, and SCMI-exported subsets. Important symbols: `CK_FLEXGEN_07..63` model a large programmable clock fabric; `CK_SCMI_*` exposes a second namespace for firmware-mediated clocks. Dependencies/integration: shared by RCC driver, DT consumers, and SCMI clients; the SCMI section is a separate ABI, not an alias of the main RCC numbering. Risks/study: sparse numbering and missing values are intentional; never compress tables assuming contiguity.

## `sources/bpf-next/include/dt-bindings/clock/st,stm32mp25-rcc.h`
Purpose: STM32MP25 RCC binding, similar to MP21 but with more buses/peripherals and a defined `STM32MP25_LAST_CLK`. Important symbols: expanded GPIO/LPSRAM/PCIe/Ethernet-switch/video clocks, large `CK_KER_*` kernel-clock region, and a separate `CK_SCMI_*` namespace. Dependencies/integration: DT clock consumers, RCC provider driver, and firmware-facing SCMI bindings all depend on these exact IDs. Risks/study: `STM32MP25_LAST_CLK` is useful for bounds checks; gaps like missing `213` and the distinct SCMI numbering are deliberate ABI details.

## `sources/bpf-next/include/dt-bindings/clock/starfive,jh7110-crg.h`
Purpose: StarFive JH7110 multi-CRG binding covering PLL, SYSCRG, AONCRG, STGCRG, ISPCRG, and VOUTCRG domains. Important symbols: each domain has its own `*_END` marker, and the SYS domain is especially broad, covering CPU/GPU/DDR/media/peripheral/audio trees. Dependencies/integration: provider identity matters because numbering restarts per CRG block; DTS consumers typically bind against separate CRG nodes. Risks/study: many clocks are finely split into APB/AHB/AXI/core/ref variants; study domain-local grouping rather than global numeric order.

## `sources/bpf-next/include/dt-bindings/clock/starfive-jh7100-audio.h`
Purpose: audio-subsystem-only clock IDs for JH7100. Important symbols: MCLK/BCLK/LRCLK paths for ADC/DAC/I2S/SPDIF/PDM plus bus and USB-related audio clocks, terminated by `JH7100_AUDCLK_END`. Dependencies/integration: used by the JH7100 audio clock provider and corresponding audio DT nodes. Risks/study: several pairs encode normal and inverted clocks (`*_BCLK_N`); consumers must request the exact variant rather than assuming polarity is configurable elsewhere.

## `sources/bpf-next/include/dt-bindings/clock/starfive-jh7100.h`
Purpose: main JH7100 top-level clock ID ABI. Important symbols: root/source clocks, CPU/bus/DDR/media/USB/VIN/VOUT/peripheral clocks, three explicit PLL outputs, and `JH7100_CLK_END` for sizing. Dependencies/integration: central contract between JH7100 clock driver and all DT consumers. Risks/study: this flat list mixes root, muxed, divided, and gate-like outputs; names carry the structural meaning because numbering alone does not.

## `sources/bpf-next/include/dt-bindings/clock/ste-ab8500.h`
Purpose: very small AB8500 PMIC/system-clock buffer ID set. Important symbols: `AB8500_SYSCLK_BUF2/3/4`, `ULP`, `INT`, `AUDIO`. Dependencies/integration: likely consumed by AB8500 clock driver and PMIC DT nodes. Risks/study: no count macro or comments beyond names, so driver/source lookup is required to understand routing semantics.

## `sources/bpf-next/include/dt-bindings/clock/ste-db8500-clkout.h`
Purpose: DB8500 external clockout selector IDs. Important symbols: two clockout channels plus source selectors `DB8500_CLKOUT_SRC_*`. Dependencies/integration: DT probably supplies both a channel ID and a source selector to the clkout driver. Risks/study: two separate numeric spaces live in one header; do not confuse output index constants with source-selection constants.

## `sources/bpf-next/include/dt-bindings/clock/stih407-clks.h`
Purpose: STiH407 clock index map grouped by hardware clockgen blocks A0/C0/D0/D2/D3. Important symbols: multiple names alias the same numeric IDs in C0, reflecting shared hardware outputs or block renames. Dependencies/integration: used by ST clockgen drivers and DTS for per-clockgen providers. Risks/study: duplicate values are intentional and meaningful; code must not assume one ID maps to one semantic name.

## `sources/bpf-next/include/dt-bindings/clock/stih410-clks.h`
Purpose: STiH410 delta on top of STiH407. Important symbols: includes `stih407-clks.h` and adds new CLOCKGEN C0/D0 outputs such as HADES and USB2 PHY clocks. Dependencies/integration: consumers inherit all STiH407 IDs plus these extensions. Risks/study: compatibility depends on preserving base numbering from the included header; only the added IDs are STiH410-specific.

## `sources/bpf-next/include/dt-bindings/clock/stih418-clks.h`
Purpose: STiH418 delta layer over STiH410. Important symbols: includes `stih410-clks.h`, redefines some D2 symbols with `#undef`, and adds HEVC/mixer/scaler-related IDs. Dependencies/integration: this header relies on inheritance plus selective override to model a variant SoC. Risks/study: redefined macros mean downstream code must include only the final SoC-specific header, not mix base and derived headers arbitrarily.

## `sources/bpf-next/include/dt-bindings/clock/stm32fx-clock.h`
Purpose: STM32F4/F7 clock binding indices for non-SYSCLOCK-derived clocks and secondary DT binding indices. Important symbols: `END_PRIMARY_CLK` and `END_PRIMARY_CLK_F7` delimit generations; some IDs are reused semantically across F4/F7 extensions like DSI or SPDIF. Dependencies/integration: comments explicitly tie these constants to `st,stm32-rcc.yaml` secondary-index usage. Risks/study: this is not a flat RCC gate list; it is a binding-layer selector space, so treating values as raw register bits would be wrong.

## `sources/bpf-next/include/dt-bindings/clock/stm32h7-clks.h`
Purpose: STM32H7 clock IDs partitioned by banks: SYS/core, oscillator, mclock, ODF, MCO, peripheral, and kernel. Important symbols: each bank has a base marker like `OSC_BANK`, `PERIF_BANK`, `KERN_BANK`; `STM32H7_MAX_CLKS` caps the namespace. Dependencies/integration: RCC/clock driver tables likely use the banked ranges directly for mux/source selection and enable lookup. Risks/study: bank marker constants share the same numeric value as the first member in that bank, so code must treat them as labels, not extra clocks.

## `sources/bpf-next/include/dt-bindings/clock/stm32mp1-clks.h`
Purpose: STM32MP1 full RCC and SCMI clock ABI. Important symbols: oscillator, bus, kernel, PLL/ODF, MCLK, timer-base, MCO, debug, DDR, and separate `CK_SCMI_*` IDs for secure/firmware-exposed clocks. Dependencies/integration: central DT contract for both native RCC consumers and firmware-routed consumers. Risks/study: numbering has intentional gaps and disjoint sections; `STM32MP1_LAST_CLK` is the bounds marker for the main namespace only.

## `sources/bpf-next/include/dt-bindings/clock/stm32mp13-clks.h`
Purpose: STM32MP13 RCC binding constants, structurally similar to MP1 but with MP13-specific IP set and SCMI export list. Important symbols: explicit PCLK/CK_TIMG clocks, wide IP clock region, DDR block, and a dedicated `CK_SCMI_*` namespace. Dependencies/integration: used by native RCC drivers and SCMI-backed clock consumers. Risks/study: the macro `STM32MP1_LAST_CLK` is retained even though this is MP13; that is a naming quirk worth noting when reading generic helper code.

## `sources/bpf-next/include/dt-bindings/clock/stratix10-clock.h`
Purpose: Intel Stratix 10 clock IDs grouped as fixed-rate, fixed-factor, PLL, peripheral-derived, and gated clocks. Important symbols: `STRATIX10_NUM_CLKS` bounds the namespace; pairs of `MAIN_*` and `PERI_*` clocks reflect alternate parent PLL domains. Dependencies/integration: used by the Stratix10 clock manager/provider and DT consumers. Risks/study: several “free” clocks sit between derived and gated sections; consumers should rely on names, not assumptions about gating or parentage from numeric ranges alone.

## `sources/bpf-next/include/dt-bindings/clock/sun20i-d1-ccu.h`
Purpose: Allwinner D1 main CCU clock IDs for PLLs, CPU/bus fabric, media, DRAM, MMC, serial, audio, USB, display, CSI, DSP, RISC-V, fanout, and CAN. Important symbols: clear `CLK_BUS_*` and `CLK_MBUS_*` splits, plus separate functional clocks like `CLK_MMC0` or `CLK_TCON_LCD0`. Dependencies/integration: DT consumers and the D1 CCU driver share this flat namespace. Risks/study: bus gates, module clocks, and MBUS gates coexist; exact clock selection matters because many peripherals need both bus and functional clocks enabled.

## `sources/bpf-next/include/dt-bindings/clock/sun20i-d1-r-ccu.h`
Purpose: reduced “R” CCU namespace for the D1 always-on domain. Important symbols: `CLK_R_AHB`, timer/TWD/PPU/IR/RTC/CPUCFG bus clocks. Dependencies/integration: separate provider from the main CCU, typically for low-power peripherals. Risks/study: sparse numbering with a gap at `1` is intentional; do not normalize it.

## `sources/bpf-next/include/dt-bindings/clock/sun4i-a10-ccu.h`
Purpose: classic Allwinner A10 CCU binding. Important symbols: root clocks plus AHB/APB gate sections, peripheral clocks, DRAM gates, and display-engine clocks. Dependencies/integration: foundational header reused by later SoCs and by `sun7i-a20-ccu.h`. Risks/study: numbering begins at `1`, not `0`; dual-license heritage and long-lived ABI mean even odd placements and omissions are fixed.

## `sources/bpf-next/include/dt-bindings/clock/sun4i-a10-pll2.h`
Purpose: tiny selector namespace for A10 PLL2 output multipliers. Important symbols: `SUN4I_A10_PLL2_{1X,2X,4X,8X}`. Dependencies/integration: likely used by a dedicated PLL2 clock provider or audio clock binding. Risks/study: separate from the main CCU namespace; consumers must not mix these IDs with `sun4i-a10-ccu.h` IDs.

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a100-ccu.h`
Purpose: Allwinner A100 main CCU subset. Important symbols: limited exported PLL/root IDs, then large peripheral/media/audio/USB/display/CSI ranges with consistent `CLK_BUS_*` separation. Dependencies/integration: consumed by A100 CCU driver and DT nodes. Risks/study: this header exposes only the clocks needed for DT ABI, not every hardware mux/divider; gaps are therefore expected.

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a100-r-ccu.h`
Purpose: A100 “R” CCU always-on domain IDs. Important symbols: `CLK_R_APB1`, timer/TWD/PWM/PPU/UART/I2C/IR/RTC bus clocks. Dependencies/integration: separate low-power provider node from the main CCU. Risks/study: names encode both bus level and peripheral, which matters because the always-on block has its own clock topology.

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a64-ccu.h`
Purpose: Allwinner A64 CCU binding. Important symbols: PLL/root clocks, many `CLK_BUS_*` gates, module clocks, USB PHY/OHCI clocks, DRAM gates, and display/audio/video clocks. Dependencies/integration: DT consumers use these IDs against the A64 CCU provider. Risks/study: sparse numbering and missing values near OHCI (`90`, `92`) are ABI artifacts, not mistakes to “clean up.”

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h6-ccu.h`
Purpose: Allwinner H6 main CCU IDs. Important symbols: adds EMCE/VP9/PCIe/HDCP/audio hub domains compared with earlier SoCs, with normal bus/module split. Dependencies/integration: H6 CCU driver and DTS consumers rely on this layout. Risks/study: PCIe and HDMI-related clocks include both ref and bus/control clocks; incorrect selection can produce partial bring-up even if bus gates are enabled.

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h6-r-ccu.h`
Purpose: H6 always-on R CCU IDs. Important symbols: `CLK_AR100`, APB1/APB2 clocks, IR/W1 functional clocks, RSB and RTC buses. Dependencies/integration: separate provider for low-power peripherals. Risks/study: this header has both bus gate IDs and standalone functional IDs (`CLK_IR`, `CLK_W1`); DT consumers may need both depending on driver design.

## `sources/bpf-next/include/dt-bindings/clock/sun50i-h616-ccu.h`
Purpose: Allwinner H616 main CCU binding. Important symbols: GPU split into `GPU0/GPU1`, many USB PHY/OHCI/EHCI clocks, dual TV/LCD outputs, and `CLK_PLL_SYSTEM_32K`. Dependencies/integration: shared ABI for H616 CCU provider and peripheral DT nodes. Risks/study: several similar multimedia/display clocks exist in parallel; names, not numeric proximity, distinguish output channel and bus role.

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-ccu.h`
Purpose: Allwinner A523 main CCU binding, notably richer than prior sunxi generations. Important symbols: many pre-divided `PLL_PERIPH0/1` outputs, separate GPU/NPU/video/audio PLL families, abundant bus/module clocks, multi-display/TCON/DSI/EDP/CSI/NPU entries. Dependencies/integration: central ABI for A523 CCU provider. Risks/study: many clocks are pre-derived frequency-specific outputs; consumers should treat them as distinct stable IDs, not infer frequency math from names alone.

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-mcu-ccu.h`
Purpose: MCU-side CCU IDs for A523 audio/DSP/NPU/timer/DMA/RISC-V subdomain. Important symbols: MCU-local audio PLL derivatives, bus clocks for DSP/NPU/RISC-V, and MCU timer/PWM clocks. Dependencies/integration: separate provider from main and R CCUs, intended for auxiliary processor or MCU subsystem. Risks/study: bus and functional clocks are interleaved; cross-domain consumers must not use these IDs against the main A523 CCU.

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-r-ccu.h`
Purpose: A523 always-on R CCU clock IDs. Important symbols: `CLK_R_AHB/APB0/APB1`, timer/PWM/SPI/UART/I2C/PPU/IR/DMA/RTC/CPUCFG bus clocks. Dependencies/integration: low-power provider for the RTC/management domain. Risks/study: more complex than earlier R CCUs due to split PPU and DMA/messagebox/spinlock coverage; still a distinct namespace.

## `sources/bpf-next/include/dt-bindings/clock/sun5i-ccu.h`
Purpose: Allwinner sun5i-era CCU binding for early low-end SoCs. Important symbols: classic AHB/APB gate layout, module clocks, DRAM gates, and display/video clocks, ending with `CLK_IEP`. Dependencies/integration: DT consumers use these IDs with the sun5i CCU provider. Risks/study: numbering mirrors old hardware register order, so gaps and nonzero starts are part of the ABI.

## `sources/bpf-next/include/dt-bindings/clock/sun6i-a31-ccu.h`
Purpose: Allwinner A31 CCU binding. Important symbols: AHB1/APB1/APB2 gates, rich MMC sample/output clocks, multiple USB PHYs, DRAM display/media gates, MIPI DSI/CSI DPHY, and GPU subclocks (`CORE/MEMORY/HYD`). Dependencies/integration: used by A31 CCU and peripheral DTS nodes. Risks/study: multiple similar display/media engines (`BE/FE/DEU/DRC`) make semantic confusion easy; the macro names are the only reliable classifier.

## `sources/bpf-next/include/dt-bindings/clock/sun6i-rtc.h`
Purpose: tiny RTC-domain clock namespace for sun6i. Important symbols: `CLK_OSC32K`, `CLK_OSC32K_FANOUT`, `CLK_IOSC`. Dependencies/integration: separate RTC clock provider, usually not the main CCU. Risks/study: these IDs represent RTC-generated roots, so they are conceptually different from bus/peripheral gate clocks in other sunxi headers.

## `sources/bpf-next/include/dt-bindings/clock/sun7i-a20-ccu.h`
Purpose: A20 extension layer over the A10 CCU binding. Important symbols: includes `sun4i-a10-ccu.h` and appends `CLK_MBUS`, `CLK_HDMI1_SLOW`, `CLK_HDMI1`, `CLK_OUT_A`, `CLK_OUT_B`. Dependencies/integration: leverages A10 ABI compatibility while exposing A20 additions. Risks/study: inclusion means all A10 IDs remain valid; only the appended tail is A20-specific.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-a23-a33-ccu.h`
Purpose: Allwinner A23/A33 CCU binding. Important symbols: bus gates for MIPI/SS/DMA/MMC/NAND/etc., module clocks for MMC/SPI/I2S/USB, DRAM/display clocks, and DSI/GPU-specific outputs. Dependencies/integration: used by A23/A33 CCU provider and consumers. Risks/study: compared with larger SoCs, the export surface is trimmed; absent clocks should not be inferred to exist just because related families appear on other sunxi parts.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-a83t-ccu.h`
Purpose: Allwinner A83T CCU IDs. Important symbols: dual CPU cluster roots `CLK_C0CPUX`/`CLK_C1CPUX`, bus gates, module clocks, DRAM gates, HDMI/MIPI/GPU subclocks. Dependencies/integration: CCU driver and DTS rely on this flat mapping. Risks/study: cluster split and GPU subclock triplet (`CORE/MEMORY/HYD`) are the notable SoC-specific details to track.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-de2.h`
Purpose: clock IDs for the sun8i DE2 display-engine sub-block rather than a full SoC CCU. Important symbols: bus and functional clocks for mixer0/1, writeback, and rotator. Dependencies/integration: likely paired with a DE2-specific clock/reset provider. Risks/study: small, domain-local namespace; IDs are not interchangeable with main CCU display IDs.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-h3-ccu.h`
Purpose: Allwinner H3 CCU binding. Important symbols: broad `CLK_BUS_*` gate coverage, module clocks for MMC/SPI/I2S/USB/media, DRAM gates, and a trailing H5-imported `CLK_BUS_SCR1`. Dependencies/integration: H3/H5-family CCU consumers use this header. Risks/study: the comment on `CLK_BUS_SCR1` shows ABI reuse across close derivatives; consumers may see IDs for blocks not present on every exact variant.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-r-ccu.h`
Purpose: generic sun8i R-domain CCU IDs. Important symbols: `CLK_AR100`, APB0 PIO/IR/TIMER/RSB/UART/I2C/TWD, plus standalone `CLK_IR`. Dependencies/integration: low-power auxiliary CCU provider. Risks/study: comment reserves value `8` for A31-specific `CLK_APB0_W1`, so sparse numbering here is intentionally cross-SoC compatible.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-r40-ccu.h`
Purpose: Allwinner R40 main CCU binding. Important symbols: extensive bus gates including SATA, dual HDMI/TVE/TVD/TCON paths, many UART/I2C lines, module clocks, DRAM gates, display/media outputs, and external outputs `CLK_OUTA/B`. Dependencies/integration: used by R40 CCU driver and DTS. Risks/study: multiple similarly named HDMI/TV/CSI/TCON clocks represent separate top/bus/output layers; careful pairing is required when reading DTS.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-tcon-top.h`
Purpose: tiny namespace for the sun8i TCON-top block. Important symbols: `CLK_TCON_TOP_TV0`, `TV1`, `DSI`. Dependencies/integration: separate provider from the main CCU for display-top routing. Risks/study: minimal header, but it shows sunxi sometimes models display routing clocks as independent providers.

## `sources/bpf-next/include/dt-bindings/clock/sun8i-v3s-ccu.h`
Purpose: Allwinner V3s CCU binding, derived from H3 but reduced. Important symbols: core bus/module/media clocks plus explicit comment that `CLK_BUS_I2S0` and `CLK_I2S0` are “not available on V3s.” Dependencies/integration: V3s CCU provider and DTS consumers. Risks/study: reserved IDs for absent clocks preserve compatibility with related families; code must not assume every listed ID corresponds to instantiated hardware.

## `sources/bpf-next/include/dt-bindings/clock/sun9i-a80-ccu.h`
Purpose: Allwinner A80 top-level CCU binding. Important symbols: dual CPU clusters, NAND/MMC/SPI/audio/display/media/GPU/SATA/MIPI clocks, and broad bus-gate coverage separated from functional clocks. Dependencies/integration: consumed by the A80 CCU driver and SoC DTS. Risks/study: this SoC exports many display/media roots as standalone clocks; bus gates alone are not enough for bring-up.

## `sources/bpf-next/include/dt-bindings/clock/sun9i-a80-de.h`
Purpose: display-engine subdomain clock IDs for A80. Important symbols: FE/BE/DEU/DRC/merge functional clocks plus corresponding DRAM and bus clocks. Dependencies/integration: separate provider for DE internals, likely used by display DT nodes. Risks/study: three parallel namespaces in one header (`CLK_*`, `CLK_DRAM_*`, `CLK_BUS_*`) require precise consumer selection.

## `sources/bpf-next/include/dt-bindings/clock/sun9i-a80-usb.h`
Purpose: USB-subsystem clock IDs for A80. Important symbols: HCI bus clocks, OHCI functional clocks, USB PHY/HSIC clocks, and a shared `CLK_USB_HSIC`. Dependencies/integration: separate provider for USB clock control. Risks/study: the mix of bus, PHY, OHCI, and HSIC clocks implies multi-clock consumers; wrong ID choice can power only part of the controller path.

## `sources/bpf-next/include/dt-bindings/clock/suniv-ccu-f1c100s.h`
Purpose: F1C100S/suniv CCU binding. Important symbols: compact bus/module/media/audio/IR clock list with classic sunxi sample/output and DRAM-gate patterns. Dependencies/integration: used by the small suniv CCU provider and DTS. Risks/study: no terminator macro; array bounds must come from driver-local knowledge or the last defined ID.

## `sources/bpf-next/include/dt-bindings/clock/sunplus,sp7021-clkc.h`
Purpose: Sunplus SP7021 clock controller IDs for gates and PLL outputs. Important symbols: gate clocks `0..63`, PLLs `64..72`, and `CLK_MAX 73`; naming mixes peripheral buses and block-level enables. Dependencies/integration: single-provider ABI for SP7021 clock controller and DTS consumers. Risks/study: unlike many other headers, gate and PLL IDs share one contiguous namespace, so code must branch on ID range or explicit metadata.

## `sources/bpf-next/include/dt-bindings/clock/tegra114-car.h`
Purpose: Tegra114 CAR binding constants with raw-enable-bit-aligned IDs plus extended derived/special clocks. Important symbols: comments document that IDs `0..159` largely mirror CAR register bits, while shared-bit cases get separate aliases above `192`; later sections expose PLLs, sync clocks, muxes, and derived sources up to `TEGRA114_CLK_CLK_MAX`. Dependencies/integration: DT consumers and CAR driver must honor the special shared-bit semantics. Risks/study: several names intentionally alias identical hardware bits (`UARTB/VFIR`, `SPDIF_IN/OUT`, VI pairs, fuse pairs), so treating IDs as simple register bits is unsafe.

## `sources/bpf-next/include/dt-bindings/clock/tegra124-car-common.h`
Purpose: common Tegra124/Tegra132 CAR binding. Important symbols: bit-aligned low IDs, extended IDs for aliases/shared bits, large PLL/derived/source namespace, audio muxes, and late additions like `PLL_M_UD`/`PLL_C_UD`. Dependencies/integration: included by SoC-specific CAR headers to preserve a shared ABI baseline. Risks/study: comments explicitly warn against blindly mapping IDs to `CLK_OUT_ENB` or reset bits; the common header already contains aliasing and SoC-family abstractions.

## `sources/bpf-next/include/dt-bindings/clock/tegra124-car.h`
Purpose: Tegra124-specific tail over `tegra124-car-common.h`. Important symbols: adds Tegra124-only IDs for `PLL_X`, `PLL_X_OUT0`, `CCLK_G`, `CCLK_LP`, and final `TEGRA124_CLK_CLK_MAX`. Dependencies/integration: consumers should include this SoC-specific header rather than the common one when targeting Tegra124. Risks/study: this file is intentionally thin; its main job is to bind common numbering to Tegra124-specific late IDs and bounds.
