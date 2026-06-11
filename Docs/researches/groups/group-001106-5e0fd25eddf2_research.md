## `sources/bpf-next/drivers/clk/imx/clk-vf610.c`
- VF610-specific clock tree bring-up for the i.MX common clock framework; defines CCM/ANATOP register offsets, parent selector tables, `pll4_audio_div_table`, `clk[VF610_CLK_END]`, suspend snapshots, and the `vf610_clocks_init()` OF entry point.
- Integrates DT fixed clocks, PLLv3/PFD/mux/divider/gate nodes, sets initial QSPI/SAI parents and rates, enables a small always-on set via `clks_init_on`, then registers a onecell provider with `CLK_OF_DECLARE`; main risks are hard `BUG_ON()` on missing MMIO nodes, strict dependence on `vf610-clock.h` index ordering and `VF610_CLK_END`, and suspend/resume only restoring selected CCM registers.

## `sources/bpf-next/drivers/clk/imx/clk.c`
- Common i.MX clock helpers and exported state: `imx_ccm_lock`, `mcore_booted`, unregister/check helpers, MMDC handshake masking, fixed-clock acquisition from DT with fallback, `imx_cscmr1_fixup()`, and non-module UART clock retention for `earlycon`/`earlyprintk`.
- Serves as shared glue for SoC clock drivers in this subtree; notable study points are the DT fallback path (`/clocks/<name>` or synthesized fixed clock), the CSCMR1 XOR quirk for odd divider encodings, and the early UART path that intentionally keeps boot console clocks enabled until `late_initcall_sync()`.

## `sources/bpf-next/drivers/clk/imx/clk.h`
- Central i.MX clock API header; exposes helper prototypes, PLL type enums, rate-table structs, composite flags, and many wrapper macros such as `imx_clk_pllv3`, `imx_clk_mux`, `imx_clk_gate2`, and `to_clk()` that convert `clk_hw` constructors into `struct clk *`.
- Integration role is architectural: SoC files stay declarative and use a uniform constructor layer backed by `imx_ccm_lock`; study carefully which macros implicitly add flags like `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, or `CLK_OPS_PARENT_ENABLE`, because those defaults materially change propagation and parent handling.

## `sources/bpf-next/drivers/clk/ingenic/Kconfig`
- Build-time menu for Ingenic clock support; defines shared `INGENIC_CGU_COMMON`, per-SoC CGU booleans (`JZ4740` through `X1830`), and `INGENIC_TCU_CLK`, with dependencies on `MIPS || COMPILE_TEST` and `MFD_SYSCON` for TCU.
- Integration is straightforward Kconfig fan-out into common CGU code plus SoC tables; main study notes are that these are mostly built-in `bool` options, defaults track `MACH_*` symbols, and TCU is separately selectable from the main CGU blocks.

## `sources/bpf-next/drivers/clk/ingenic/Makefile`
- Makefile glue mapping Kconfig selections to objects: shared `cgu.o pm.o`, one object per SoC CGU table, and standalone `tcu.o`.
- Integration note: the common CGU runtime is only linked when `CONFIG_INGENIC_CGU_COMMON` is set, while the TCU driver is independent; this file is the build boundary between descriptor-only SoC files and shared implementation.

## `sources/bpf-next/drivers/clk/ingenic/cgu.c`
- Generic Ingenic CGU engine implementing PLL, mux, divider, fixed-divider, gate, and custom-clock behavior from descriptor tables; key symbols are `ingenic_pll_*` ops, `ingenic_clk_*` ops, `ingenic_register_clock()`, `ingenic_cgu_new()`, and `ingenic_cgu_register_clocks()`.
- This is the main integration layer for all Ingenic SoC files: each `ingenic_cgu_clk_info[]` entry becomes a registered `clk`; risks are descriptor-driven `BUG_ON()` failures, parent-index translation through sparse `-1` arrays, and hardware stability depending entirely on correct `busy_bit`/`stable_bit`/divider-table metadata.

## `sources/bpf-next/drivers/clk/ingenic/cgu.h`
- Descriptor model for the Ingenic CGU framework; defines `ingenic_cgu_pll_info`, `mux/div/gate/fixdiv/custom` metadata, the `CGU_CLK_*` type bitmask in `ingenic_cgu_clk_info`, and runtime containers `ingenic_cgu` and `ingenic_clk`.
- This header is effectively the ABI between SoC clock tables and `cgu.c`; study notes are that the `union` only makes sense for matching `type` bits, parent references are by index into the same table, and small metadata mistakes directly translate into wrong register programming.

## `sources/bpf-next/drivers/clk/ingenic/jz4725b-cgu.c`
- JZ4725B CGU description plus OF init; defines register offsets, PLL/divider tables, `jz4725b_cgu_clocks[]`, and `jz4725b_cgu_init()` which hands the table to the generic CGU runtime and registers PM syscore hooks.
- Integration role is purely declarative, covering external clocks, core/bus dividers, peripheral mux/div/gate clocks, RTC selection, and UDC PHY; notable risks/study notes are the explicit “not sure” parent comments, the comment claiming `EXT512` behaves like `/256`, and the single static `cgu` pointer pattern reused by the family.

## `sources/bpf-next/drivers/clk/ingenic/jz4740-cgu.c`
- JZ4740 SoC clock table with one PLL, core bus dividers, multimedia/peripheral clocks, and an OF-only init path via `CLK_OF_DECLARE_DRIVER`; also defines several PLL bit macros that document the hardware register layout even though the generic engine consumes descriptor data.
- Integration is similar to JZ4725B but with slightly different LCD/UHC/UDC topology and separate UART0/UART1 clocks; risks are the custom `clear_to_gate` UDC gate in `CGU_REG_SCR`, reliance on critical flags only for `cclk`/`mclk`, and the fact that PM behavior is delegated to shared `pm.c`.

## `sources/bpf-next/drivers/clk/ingenic/jz4755-cgu.c`
- JZ4755 clock table, explicitly “heavily based on JZ4725b”; adds `ext half`, split `h0clk/h1clk`, TVE, more gate-only engines, and simple-mfd-oriented comments on probing children from the CGU node.
- Integration role is another descriptor pack for `cgu.c`; study notes are the mix of SoC-specific muxing and several “not sure” parent annotations, plus the absence of the critical-clock comments/flags seen in some earlier SoC files, which makes correct consumer usage more important.

## `sources/bpf-next/drivers/clk/ingenic/jz4760-cgu.c`
- JZ4760 descriptor file with two PLLs, a custom `jz4760_cgu_calc_m_n_od()` routine, many mux/div/gate combinations for USB/GPU/LCD/GPS/PCM/MMC/SSI, and aliases JZ4760B to the same init function.
- Integration note: this is the first visibly richer dual-PLL topology in the subset; risks/study points are the explicit `TODO` that PLL1 can depend on PLL0 but is not modeled, the reused static parent tables with sparse `-1` slots, and the comment that JZ4760B differences are known but not implemented.

## `sources/bpf-next/drivers/clk/ingenic/jz4770-cgu.c`
- JZ4770 clock table with dual PLLs, more split bus domains, multimedia clocks, and a custom `uhc_phy` clock implemented by `jz4770_uhc_phy_ops` directly toggling `OPCR`/`USBPCR1`.
- Integration role is again descriptor-driven registration, but custom clocks now depend on a file-global `cgu` pointer; study notes are the `C1CLK` gate using `OPCR` semantics rather than a normal clock gate, the `TODO` on PLL1 dependency, and the need to track which gates are true hardware gates versus side-effect control bits.

## `sources/bpf-next/drivers/clk/ingenic/jz4780-cgu.c`
- JZ4780 CGU definition with four PLLs (`APLL/MPLL/EPLL/VPLL`), custom OTG PHY rate/enable ops, a `core1` power-up clock, many high-level mux/div clocks (`CPU`, `DDR`, `VPU`, `LCD*`, `MSC*`, `UHC`, `GPU`, `HDMI`, `BCH`), and numerous gates.
- Integration is more complex than earlier Ingenic parts: descriptor tables plus custom `clk_ops` model nonstandard hardware control; main risks are the heavy reliance on sparse parent arrays, global `cgu` access from custom ops, and enable-only/power-sequencing behavior in `jz4780_core1_enable()` that acts more like CPU bring-up than a conventional clock gate.

## `sources/bpf-next/drivers/clk/ingenic/pm.c`
- Shared Ingenic PM syscore hook; stores a single `ingenic_cgu_base` and toggles `LCR_LOW_POWER_MODE` in `CGU_REG_LCR` on suspend/resume.
- Integration is minimal but cross-cutting, because every SoC init file calls `ingenic_cgu_register_syscore()`; the main risk is the singleton global base, so multiple CGU instances would race/overwrite each other, and only one low-power bit is managed here.

## `sources/bpf-next/drivers/clk/ingenic/pm.h`
- Tiny interface header with a forward declaration of `struct ingenic_cgu` and the `ingenic_cgu_register_syscore()` prototype.
- Its role is just to decouple SoC tables from the PM implementation; the single interesting study note is that the apparently harmless API hides global state in `pm.c`.

## `sources/bpf-next/drivers/clk/ingenic/tcu.c`
- TCU clock provider for timer channels, watchdog, and OST; key symbols are `ingenic_soc_info`, `ingenic_tcu_clk_info`, per-channel `clk_ops`, static parent set `{pclk, rtc, ext}`, `ingenic_tcu_probe()`, and syscore PM hooks that suspend/resume the upstream TCU clock.
- Integration role is separate from the main CGU: it consumes a syscon/regmap-backed TCU block, optionally enables a parent `tcu` clock from DT, registers up to 10 clocks via `of_clk_add_hw_provider`, and uses per-SoC capability flags; risks are the singleton `ingenic_tcu`, temporary ungating to access timer registers, and legacy DT compatibility paths that may boot only with workarounds if the `tcu` parent clock is missing.

## `sources/bpf-next/drivers/clk/ingenic/x1000-cgu.c`
- X1000 clock table with APLL/MPLL, custom OTG PHY ops, a special I2S PLL using `rational_best_approximation()`, and a rate hook that zeroes `I2SCDR1` so hardware recomputes the divider.
- Integration role is a modern single-table SoC definition for CPU/AHB/PCLK/DDR/MAC/I2S/LCD/MSC/OTG/SSI/RTC plus peripheral gates; key study notes are the hardware-specific I2S PLL behavior, the global `cgu` dependency in USB PHY ops, and the mix of conventional CGU descriptors with one PLL implemented through the generic PLL descriptor but custom math/hook callbacks.

## `sources/bpf-next/drivers/clk/ingenic/x1830-cgu.c`
- X1830 descriptor file with four PLLs using a large sparse `pll_od_encoding[]`, a custom USB PHY gate, and mux/div/gate trees for CPU, DDR, MAC, LCD, MSC, SSI, RTC, and peripheral blocks.
- Integration is structurally similar to X1000 but with more PLL sources and split `CLKGR0/CLKGR1`; risks/study notes are the unusual OD encoding table, bypass bits living in shared `CPPCR`, and the OTG PHY being modeled as power/gate control only with no rate-selection API.

## `sources/bpf-next/drivers/clk/keystone/Kconfig`
- Kconfig surface for Keystone/K3-related clock drivers: legacy `COMMON_CLK_KEYSTONE`, firmware-backed `TI_SCI_CLK`, optional `TI_SCI_CLK_PROBE_FROM_FW`, and `TI_SYSCON_CLK`.
- Integration note: unlike Ingenic, these are mostly `tristate` and split along legacy PSC/PLL, TI SCI firmware, and syscon-gate paths; the explicit warning in `TI_SCI_CLK_PROBE_FROM_FW` is important because it trades coverage/debuggability for boot-time cost.

## `sources/bpf-next/drivers/clk/keystone/Makefile`
- Build mapping for Keystone drivers: legacy `pll.o gate.o`, SCI-backed `sci-clk.o`, and generic syscon-backed `syscon-clk.o`.
- This file marks the implementation split between direct MMIO clock control and firmware-mediated clocks; there is no shared Keystone runtime comparable to Ingenic `cgu.c`.

## `sources/bpf-next/drivers/clk/keystone/gate.c`
- PSC gate-clock driver for Keystone 2 devices; models each gate as `clk_psc`, uses `psc_config()` to manipulate `MDCTL/MDSTAT/PDCTL/PDSTAT/PTCMD/PTSTAT`, and registers clocks directly from DT nodes with `reg-names` `control` and `domain`.
- Integration role is legacy MMIO-controlled gating rather than a descriptor framework; key risks are the global `domain_transition_base` discovered from domain 0, fixed-count busy-wait loops with no robust timeout error propagation, and hard dependency on a valid parent clock from DT.

## `sources/bpf-next/drivers/clk/keystone/pll.c`
- Keystone PLL support centered on recalc-only frequency computation from multiplier, divider, and optional post-divider registers; also contains simple DT-instantiated divider and mux helpers for child clocks.
- Integration is via several `CLK_OF_DECLARE` compat strings (`pll-clock`, `main-pll-clock`, `pll-divider-clock`, `pll-mux-clock`); main study notes are the split between “main PLL” and normal PLL register layouts, the lack of set_rate/enable ops, and the helper’s mixed error-return style that falls back to `NULL` in one path.

## `sources/bpf-next/drivers/clk/keystone/sci-clk.c`
- TI SCI clock provider that proxies prepare/unprepare, rate, and parent operations to firmware through `ti_sci_clk_ops`; important symbols are `sci_clk_provider`, `sci_clk`, `_sci_clk_build()`, `sci_clk_get()`, and the DT-vs-firmware scanning routines gated by `CONFIG_TI_SCI_CLK_PROBE_FROM_FW`.
- Integration role is dynamic: the provider discovers clocks, synthesizes names like `clk:<dev_id>:<clk_id>`, registers `clk_hw`s with `devm_clk_hw_register()`, and exposes them through an OF provider with 2-cell specifiers; risks/study notes are synthetic parent naming, list/dedup scan complexity, cached determine-rate results, and the fact that parent topology is only modeled inside what firmware reports.

## `sources/bpf-next/drivers/clk/keystone/syscon-clk.c`
- Small generic syscon/regmap-backed gate-clock driver; defines `ti_syscon_gate_clk_priv`, per-clock static tables for AM654/AM64/AM62 variants, and a probe path that maps MMIO, builds a regmap, registers one or many gate clocks, then adds an OF provider.
- Integration is simple compared with PSC or SCI clocks: each clock is just a bit in a syscon register, optionally with a parent; study notes are partial-registration tolerance (`dev_warn` per clock), the explicit parent requirement for `ti,am62-audio-refclk`, and the absence of any hardware handshake or rate logic.

## `sources/bpf-next/drivers/clk/kunit_clk_assigned_rates.h`
- Tiny KUnit support header defining two fixed assigned-rate constants: `ASSIGNED_RATES_0_RATE` and `ASSIGNED_RATES_1_RATE`.
- Integration role is test data, not runtime logic; the only real risk is silent drift if tests or fixtures assume different nominal rates than these macros encode.

## `sources/bpf-next/drivers/clk/mediatek/Kconfig`
- Large configuration menu for MediaTek clock support; defines the common core (`COMMON_CLK_MEDIATEK`), optional FHCTL support, and a broad matrix of SoC-wide and subsystem-specific driver options from MT2701 through MT8516.
- This file is pure build/configuration metadata, but it reveals the architectural pattern: base SoC options select the common clock core, many subsystem drivers depend on the base SoC symbol, and several defaults auto-enable companion blocks; study focus should be on dependency fan-out and default selections rather than runtime behavior, since no implementation is visible here.
