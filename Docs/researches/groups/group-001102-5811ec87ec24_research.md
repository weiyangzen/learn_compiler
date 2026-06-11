## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3670.c`
Purpose: Hi3670 SoC clock controller driver that declaratively describes multiple clock domains (`crgctrl`, `pctrl`, `pmuctrl`, `sctrl`, `iomcu`, `media1`, `media2`) and binds each DT compatible to an init routine. Important symbols are the large `hisi_*_clock` descriptor arrays, the parent-name tables for muxes, and `hi3670_clk_match_table`/`hi3670_clk_probe`.
Dependencies/integration: relies on `dt-bindings/clock/hi3670-clock.h`, common clock framework, OF matching, and helper registrars from local `clk.c`/`clk.h`. The integration model is pure data-driven registration: `hisi_clk_init()` allocates a onecell provider and each init routine registers fixed-rate, gate, mux, factor, and divider clocks in domain-local namespaces.
Risks/study notes: this file is mostly topology and register encoding, so correctness depends on exact IDs, parent names, register offsets, bit positions, and HIWORD-mask usage. Some clocks reuse identical gate bits for clock/pclk pairs, and many mux tables contain `"clk_invalid"` placeholders; those are intentional but make parent-index mistakes easy and worth cross-checking against hardware docs/DT consumers.

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi6220-stub.c`
Purpose: stub clock driver exposing a single rate-changeable ACPU clock via mailbox/SRAM protocol rather than direct CCM programming. Key pieces are `struct hi6220_stub_clk`, the DFS SRAM offsets (`ACPU_DFS_*`), mailbox message layout, and `hi6220_stub_clk_ops`.
Dependencies/integration: uses `syscon_regmap_lookup_by_phandle()` for SRAM-backed DFS state, mailbox framework for firmware communication, and registers one OF clock provider named `"acpu0"`. Only `HI6220_STUB_ACPU0` is actually implemented even though more stub IDs are defined.
Risks/study notes: error handling is shallow in rate paths; `regmap_read/write()` and `mbox_send_message()` results are ignored. `determine_rate` constrains by firmware-exposed max/lock registers, but `set_rate` does not revalidate; unsupported IDs only log errors, so extension work needs to wire real per-ID behavior rather than assume the enum is complete.

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi6220.c`
Purpose: full Hi6220 clock tree description split across AO, sysctrl, media, pmctrl, and acpu-sctrl domains. It encodes fixed roots, fixed factors, muxes, gates, and Hi6220-specific dividers, then registers each domain early through `CLK_OF_DECLARE(_DRIVER)`.
Dependencies/integration: depends on `dt-bindings/clock/hi6220-clock.h`, common clock framework, and local helpers including `hi6220_clk_register_divider()` for the SoC-specific divider semantics. Consumers see separate DT providers for each compatible block rather than one platform driver.
Risks/study notes: registration is mostly fire-and-forget; some helper calls continue on individual failures, so partial trees are possible. Naming is important because many later clocks depend on parent strings defined here; there is also a mix of critical/ignore-unused flags that encode boot assumptions and may affect power management if altered.

## `sources/bpf-next/drivers/clk/hisilicon/clk-hip04.c`
Purpose: minimal HiP04 clock driver registering only three fixed-rate clocks. `hip04_fixed_rate_clks` is the entire hardware model.
Dependencies/integration: uses `hisi_clk_init()` and `hisi_clk_register_fixed_rate()`, with early OF registration via `CLK_OF_DECLARE`. No runtime probe or writable clock operations exist.
Risks/study notes: trivial logic means the main risk is binding/ID mismatch with `dt-bindings/clock/hip04-clock.h`. It is a good reference for the simplest usage of the shared HiSilicon helper layer.

## `sources/bpf-next/drivers/clk/hisilicon/clk-hisi-phase.c`
Purpose: implements a generic HiSilicon phase-adjustable clock backed by a register field whose encoded values map to explicit degrees. Important symbols are `struct clk_hisi_phase`, `hisi_phase_regval_to_degrees()`, `hisi_phase_degrees_to_regval()`, and exported `clk_register_hisi_phase()`.
Dependencies/integration: sits under the common clock framework and is called by `hisi_clk_register_phase()` in `clk.c`. Callers supply per-clock phase tables, register offsets, width/shift, and lock.
Risks/study notes: only exact degree values listed in `phase_degrees[]` are supported; unsupported inputs return `-EINVAL`. Register access is fully generic, so bad mask/shift/table data from callers will silently misprogram hardware.

## `sources/bpf-next/drivers/clk/hisilicon/clk-hix5hd2.c`
Purpose: Hix5HD2 clock driver combining fixed clocks, muxes, simple gates, and a custom “complex clock” type for Ethernet/SATA/USB blocks that require coordinated ctrl/phy register sequencing. Core custom logic lives in `clk_ether_*`, `clk_complex_*`, and `hix5hd2_clk_register_complex()`.
Dependencies/integration: uses shared HiSilicon helpers for standard clocks and registers custom clocks manually with `clk_register()`. OF integration is early via `CLK_OF_DECLARE`.
Risks/study notes: the complex clocks embed hardware bring-up/reset timing via `mdelay()`, so sequencing bugs here are high impact. Memory management is mixed: standard helpers use managed/shared patterns elsewhere, but complex clocks allocate with `kzalloc_obj` and never expose unregister paths in this file.

## `sources/bpf-next/drivers/clk/hisilicon/clk.c`
Purpose: shared HiSilicon clock registration library that maps MMIO resources, allocates `clk_onecell_data`, and wraps common clock registrations for fixed-rate, fixed-factor, mux, phase, divider, gate, separated gate, and Hi6220 custom divider types. `hisi_clk_lock` is the shared serialization primitive for MMIO clock ops.
Dependencies/integration: every HiSilicon driver in this subset consumes these helpers through `clk.h`. `hisi_clk_alloc()` is for platform-driver style probing; `hisi_clk_init()` is for pure OF init paths.
Risks/study notes: cleanup behavior is inconsistent by helper: some roll back on failure, `hisi_clk_register_phase()` returns immediately without unregistering prior successes, and `hisi_clk_register_gate_sep()`/`hi6220_clk_register_divider()` only log-and-continue. `hisi_clk_init()` uses unmanaged `of_iomap()`/`kzalloc()`, so lifetime is effectively “forever after boot.”

## `sources/bpf-next/drivers/clk/hisilicon/clk.h`
Purpose: central interface/header for the HiSilicon clock helpers and descriptor formats. It defines the per-clock descriptor structs used by the data tables across SoC drivers and exposes registration APIs.
Dependencies/integration: ties together common clock framework types with local helper functions in `clk.c`, `clkgate-separated.c`, `clkdivider-hi6220.c`, and `clk-hisi-phase.c`. The `hisi_clk_unregister(type)` macro generates unregister helpers used by CRG-style drivers.
Risks/study notes: several fields are raw C strings or mutable pointers (`char *name`, non-const phase arrays/table pointers), reflecting the older kernel style here. Understanding each descriptor struct is key because most SoC files are almost entirely arrays of these records.

## `sources/bpf-next/drivers/clk/hisilicon/clkdivider-hi6220.c`
Purpose: custom divider implementation for Hi6220, mainly to handle a write-mask bit (`mask_bit`) and an auto-generated linear divider table. Key logic is in `hi6220_clkdiv_*` ops and `hi6220_register_clkdiv()`.
Dependencies/integration: used only through `hi6220_clk_register_divider()` in `clk.c` and the Hi6220 SoC clock driver. It reuses generic divider helpers for rate math but wraps MMIO writes and table creation.
Risks/study notes: the divider table is heap-allocated per clock and never freed on successful registration, which is fine for boot-time permanent clocks but worth noting. `set_rate` assumes `divider_get_val()` succeeds and always returns 0 after programming; no readback/ack exists.

## `sources/bpf-next/drivers/clk/hisilicon/clkgate-separated.c`
Purpose: custom gate clock for hardware that exposes distinct enable, disable, and status registers at fixed offsets. `struct clkgate_separated` and `hisi_register_clkgate_sep()` are the core API.
Dependencies/integration: registered via `hisi_clk_register_gate_sep()` and used heavily by HiSilicon SoC tables with `_gate_sep` arrays. It plugs into the generic clock framework with standard enable/disable/is_enabled ops.
Risks/study notes: `flags` is stored in the struct but not used by the ops, so any caller expecting extra semantics from `clk_gate_flags` will not get them here. The implementation performs a status read after writes, likely as a posted-write barrier.

## `sources/bpf-next/drivers/clk/hisilicon/crg-hi3516cv300.c`
Purpose: combined clock/reset generator driver for Hi3516CV300 core CRG and sysctrl CRG, using a platform-driver model instead of `CLK_OF_DECLARE`. It registers fixed clocks, muxes, gates, and a reset controller, with per-compatible function tables in `hisi_crg_funcs`.
Dependencies/integration: depends on `clk.c` helper APIs, `crg.h`, and `reset.c`. Probe allocates `hisi_crg_dev`, initializes resets with `hisi_reset_init()`, registers clocks, then publishes them via OF onecell provider.
Risks/study notes: unwind paths are explicit and cleaner than older OF-init drivers. The internal clock IDs start at offset 64 to avoid overlap with public dt-binding IDs, so understanding the local namespace split matters when tracing consumers.

## `sources/bpf-next/drivers/clk/hisilicon/crg-hi3798cv200.c`
Purpose: CRG/reset driver for Hi3798CV200 core and sysctrl domains, adding phase-clock support on MMC in addition to fixed, mux, and gate clocks. Main registration flow mirrors the Hi3516CV300 CRG driver but includes `hisi_clk_register_phase()`.
Dependencies/integration: uses local CRG/reset infrastructure plus `clk-hisi-phase.c` for MMC sample/drive phase clocks. Platform probe selects domain-specific registration callbacks through `of_device_get_match_data()`.
Risks/study notes: phase clocks are registered before the fixed-rate parents they reference, which is acceptable in common clk by name but makes ordering worth noticing. Like other CRG drivers, failure rollback does not explicitly unregister phase clocks because that helper is resource-managed.

## `sources/bpf-next/drivers/clk/hisilicon/crg.h`
Purpose: small glue header defining `hisi_crg_funcs` and `hisi_crg_dev` for platform-style HiSilicon CRG drivers. It abstracts “register/unregister clocks” away from the common probe/remove path.
Dependencies/integration: used by `crg-hi3516cv300.c` and `crg-hi3798cv200.c`, alongside reset and clock helper layers.
Risks/study notes: minimal abstraction; it assumes a reset controller is always co-owned with the clock provider in `hisi_crg_dev`, even though register callbacks themselves only manage clocks.

## `sources/bpf-next/drivers/clk/hisilicon/reset.c`
Purpose: generic HiSilicon reset controller implementation that encodes reset lines as `(offset << 8) | bit` and manipulates bits directly in a mapped MMIO bank. Key functions are `hisi_reset_of_xlate()`, `hisi_reset_assert()`, `hisi_reset_deassert()`, `hisi_reset_init()`, and `hisi_reset_exit()`.
Dependencies/integration: used by CRG platform drivers; exposes a `reset_controller_dev` to DT consumers. It uses spinlocking around read-modify-write on the reset register block.
Risks/study notes: `hisi_reset_init()` ignores the return value of `reset_controller_register()`, so registration failure would be silent. The encoding convention is entirely local; DT reset specifiers must match the shift/mask scheme exactly.

## `sources/bpf-next/drivers/clk/hisilicon/reset.h`
Purpose: public header for the reset helper, including `CONFIG_RESET_CONTROLLER` stubs. It lets CRG drivers compile either with full reset support or no-op fallback.
Dependencies/integration: included by CRG drivers and `reset.c`.
Risks/study notes: the stub `hisi_reset_init()` returns `0`, so callers use null checks rather than `IS_ERR()` semantics. That behavior is visible in probe paths and shapes error handling.

## `sources/bpf-next/drivers/clk/imgtec/Kconfig`
Purpose: Kconfig entry for the Imagination Boston board clock driver. It defines `COMMON_CLK_BOSTON` as a bool gated by `MIPS || COMPILE_TEST` and selects `MFD_SYSCON`.
Dependencies/integration: this option controls compilation of `clk-boston.o` in the local `Makefile`.
Risks/study notes: because it is `bool`, the driver is always built-in when enabled; there is no module path in this subset.

## `sources/bpf-next/drivers/clk/imgtec/Makefile`
Purpose: single-line build rule mapping `CONFIG_COMMON_CLK_BOSTON` to `clk-boston.o`.
Dependencies/integration: directly paired with the Kconfig symbol in the same directory.
Risks/study notes: none beyond the obvious one-object build.

## `sources/bpf-next/drivers/clk/imgtec/clk-boston.c`
Purpose: early DT clock provider for MIPS Boston boards that derives input/system/CPU clock rates from a platform MMCM divisor register. `clk_boston_setup()` reads the syscon register, computes frequencies, and publishes three fixed-rate clocks.
Dependencies/integration: depends on parent syscon regmap, `dt-bindings/clock/boston-clock.h`, and uses `CLK_OF_DECLARE` for early bring-up so CPU frequency is available to timer/GIC code.
Risks/study notes: there is no unregister path because this is boot-time infrastructure. Frequency math assumes the MMCM register fields are valid and nonzero; bad firmware values would produce bogus fixed clocks.

## `sources/bpf-next/drivers/clk/imx/Kconfig`
Purpose: top-level i.MX clock-driver Kconfig matrix, defining the shared `MXC_CLK` infrastructure and many SoC-specific driver options. It mixes `def_bool` SoC auto-enables with explicit `tristate` options for newer SoCs.
Dependencies/integration: feeds the `drivers/clk/imx/Makefile`, with several symbols also selecting support libraries like `MXC_CLK_SCU` or `AUXILIARY_BUS`.
Risks/study notes: build topology is nontrivial; enabling one SoC often implicitly selects `MXC_CLK`. For subset-A research, this file explains why shared objects like `mxc-clk.o` are compiled even when only one SoC clock driver is chosen.

## `sources/bpf-next/drivers/clk/imx/Makefile`
Purpose: build graph for the i.MX clock subsystem. It aggregates many common helper objects into `mxc-clk.o` and conditionally adds SoC-specific clock drivers based on Kconfig.
Dependencies/integration: tightly coupled to `imx/Kconfig`; the early files in this work item are part of `mxc-clk-objs`.
Risks/study notes: understanding whether a helper is linked broadly or only for specific SoCs starts here. Shared helpers are always part of `mxc-clk.o` whenever `CONFIG_MXC_CLK` is enabled.

## `sources/bpf-next/drivers/clk/imx/clk-busy.c`
Purpose: wrappers around generic divider and mux clocks that wait on a hardware “busy” bit after rate or parent changes. Important pieces are `clk_busy_wait()`, `struct clk_busy_divider`, `struct clk_busy_mux`, and the exported constructors.
Dependencies/integration: relies on generic `clk_divider_ops`/`clk_mux_ops`, global `imx_ccm_lock`, and a busy status register/bit supplied by SoC code.
Risks/study notes: the wait loop polls for up to 10 ms and returns `-ETIMEDOUT`; callers must handle that. Only set operations are wrapped, so stale hardware state before the call is not validated.

## `sources/bpf-next/drivers/clk/imx/clk-composite-7ulp.c`
Purpose: composite-clock constructor for i.MX7ULP/i.MX8ULP PCC slices, optionally assembling mux, fractional divider, and gate around a single register. It also includes a special gate enable path (`pcc_gate_enable`) that ungates then releases software reset.
Dependencies/integration: uses `clk_fractional_divider_ops`, `clk_mux_ops`, `clk_gate_ops`, and `imx_ccm_lock`; exported `imx8ulp_clk_hw_composite()` is public, while the 7ULP variant is local helper style.
Risks/study notes: the function returns `NULL` when the PCC presence bit (`PCG_PR_MASK`) is clear, not an error pointer, so callers must treat absence distinctly. It forcibly clears gate state during registration to synchronize software/hardware assumptions.

## `sources/bpf-next/drivers/clk/imx/clk-composite-8m.c`
Purpose: i.MX8M composite clock implementation with custom two-stage divider math, mux double-write behavior, and M-core-aware gate handling. Main API is `__imx8m_clk_hw_composite()`.
Dependencies/integration: builds mux/divider/gate sub-clocks on one register using `imx_ccm_lock`, exported to SoC-specific i.MX8M drivers outside this prompt. `composite_flags` selects core/bus/general semantics.
Risks/study notes: `imx8m_clk_composite_compute_dividers()` brute-forces pre/post dividers and may return closest rather than exact rates. The mux write-twice behavior is hardware-specific and important; removing it would risk mismatched SEL_A/B state.

## `sources/bpf-next/drivers/clk/imx/clk-composite-93.c`
Purpose: i.MX93 composite root clock implementation with explicit busy polling, TrustZone/whitelist-based read-only fallback, and combined mux/divider/gate registration. `imx93_clk_composite_flags()` is the exported constructor.
Dependencies/integration: uses `imx_ccm_lock`, `readl_poll_timeout_atomic()`, and security/authentication metadata in adjacent registers (`AUTHEN_OFFSET`). SoC drivers pass a `domain_id` to decide whether software may control the slice.
Risks/study notes: authorization state changes behavior drastically: unauthorized domains get read-only mux/divider composites with no gate. Busy timeouts are logged but not fatal beyond returning errors to callers.

## `sources/bpf-next/drivers/clk/imx/clk-cpu.c`
Purpose: synthetic CPU clock wrapper that sequences CPU rate changes through a bypass/step clock, PLL reprogramming, and divider resynchronization. Important fields in `struct clk_cpu` are the dependent clocks `div`, `mux`, `pll`, and `step`.
Dependencies/integration: used by SoC clock trees that need coordinated CPU-parent switching rather than direct PLL rate writes. It delegates actual rate/parent operations to ordinary `struct clk *` handles.
Risks/study notes: after PLL reprogramming it ignores the return value from the final `clk_set_parent()` and divider `clk_set_rate()`, so partial failure is possible. `recalc_rate` simply returns the divider’s rate, making the wrapper a view over subordinate clocks rather than a hardware-backed register.

## `sources/bpf-next/drivers/clk/imx/clk-divider-gate.c`
Purpose: divider clock whose enabled state is encoded by the divider field being nonzero, with cached divider values preserved across disable/enable. Exports `imx_clk_hw_divider_gate()`.
Dependencies/integration: extends generic divider behavior and uses `imx_ccm_lock`. It supports read-only mode and defaults to one-based divider semantics.
Risks/study notes: enabling without a cached preset divider returns `-EINVAL`, so consumers must set a valid rate before first enable if hardware boots with zero. Disabling writes `0` directly to the divider register, which assumes that value cleanly gates hardware.

## `sources/bpf-next/drivers/clk/imx/clk-fixup-div.c`
Purpose: divider subclass that lets callers mutate the final register value through a `fixup` callback before writing. `struct clk_fixup_div` wraps generic divider ops but customizes `set_rate`.
Dependencies/integration: used by SoC-specific drivers where divider bits share a register with extra mode bits or require special write encoding. It depends on `imx_ccm_lock`.
Risks/study notes: rate calculation is simplified to `parent_rate / rate` with zero-based encoding and no rounding sophistication beyond clipping to field width. The quality of behavior depends entirely on the supplied `fixup()` function.

## `sources/bpf-next/drivers/clk/imx/clk-fixup-mux.c`
Purpose: mux subclass with a post-selection fixup hook that can adjust the register write beyond the raw parent index. Core logic is `clk_fixup_mux_set_parent()`.
Dependencies/integration: used for mux registers whose hardware encoding or sideband bits are not representable by the plain common-clock mux helper. It serializes with `imx_ccm_lock`.
Risks/study notes: unlike the generic mux-table helper, it writes the raw `index << shift` before fixup rather than using a value table. Any nontrivial encoding must be fully handled by the callback.

## `sources/bpf-next/drivers/clk/imx/clk-frac-pll.c`
Purpose: fractional PLL driver for i.MX8M-style PLLs, supporting prepare/unprepare, recalc, determine, and set-rate by programming integer and fractional divider fields. Key helpers are `clk_wait_lock()`, `clk_wait_ack()`, and `imx_clk_hw_frac_pll()`.
Dependencies/integration: uses poll-based lock/ack waits, common clock framework, and direct MMIO field manipulation. It is exported for SoC drivers building PLL roots.
Risks/study notes: the implementation intentionally keeps output divider at 2 for simpler math. `set_rate` assumes the requested rate can be represented by the fixed formula and does not reject approximation beyond generic arithmetic truncation.

## `sources/bpf-next/drivers/clk/imx/clk-fracn-gppll.c`
Purpose: generalized fractional/integer GPPLL driver backed by explicit rate tables and hardware programming sequences. Important symbols are `struct clk_fracn_gppll`, exported tables `imx_fracn_gppll` / `imx_fracn_gppll_integer`, and constructors `imx_clk_fracn_gppll*()`.
Dependencies/integration: used by newer i.MX SoCs; relies on read/poll/write MMIO, `FIELD_GET/PREP`, and table-driven exact operating points. `determine_rate` chooses the nearest supported table entry not exceeding the request.
Risks/study notes: `clk_fracn_gppll_set_rate()` does not null-check `imx_get_pll_settings()` before dereferencing, so callers must request only table-supported rates. Recalc falls back to formula math if no table match is found, which may differ slightly from nominal rounded rates.

## `sources/bpf-next/drivers/clk/imx/clk-gate-93.c`
Purpose: i.MX93 LPCG/root gate implementation with low-power-mode programming, authorization-based read-only fallback, and optional shared reference counting. Main API is `imx93_clk_gate()`.
Dependencies/integration: depends on `AUTHEN_OFFSET` policy bits, `imx_ccm_lock`, and optional `share_count` storage supplied by higher-level SoC code. It uses `CLK_OPS_PARENT_ENABLE` plus `CLK_SET_RATE_PARENT`.
Risks/study notes: gate control may write either direct mode or low-power mode registers depending on `CPULPM_EN`, so debugging requires knowing the clock slice’s operating mode. Unauthorized domains silently get read-only clocks, which changes failure mode from runtime errors to immutable topology.

## `sources/bpf-next/drivers/clk/imx/clk-gate-exclusive.c`
Purpose: gate subclass that refuses enable if any mutually exclusive gate bit in the same register is already active. `exclusive_mask` encodes the conflict set.
Dependencies/integration: thin wrapper around generic `clk_gate_ops`, serialized only by the underlying register access. Used when hardware exposes multiple alternate outputs sharing resources.
Risks/study notes: the exclusivity check is a plain register snapshot before enabling, so it guards software races poorly if some other agent changes the register concurrently. Disabling is identical to a normal gate.

## `sources/bpf-next/drivers/clk/imx/clk-gate2.c`
Purpose: i.MX “gate2” implementation for two-bit CGR-style gates, with programmable enable value/mask and optional shared-count semantics. Exported constructor is `clk_hw_register_gate2()`.
Dependencies/integration: widely used by older i.MX SoC clock trees (`imx31`, `imx35`, etc.), synchronized by `imx_ccm_lock` from callers. The gate state is compared against `cgr_val/cgr_mask` rather than a single bit.
Risks/study notes: share-count underflow is only warned, not fatal. Because this is the base gate primitive for many SoC files, understanding its `cgr_val` encoding is important when reading those clock tables.

## `sources/bpf-next/drivers/clk/imx/clk-gpr-mux.c`
Purpose: mux clock backed by a syscon regmap rather than direct MMIO, intended for GPR-controlled parent selection. `imx_clk_gpr_mux()` looks up a compatible syscon and registers a mux using a value table.
Dependencies/integration: depends on `syscon_regmap_lookup_by_compatible()` and generic mux-index/value helpers. It is exported for use by SoC-specific clock drivers that share GPR blocks with other subsystems.
Risks/study notes: `get_parent()` returns `0` on error after logging, so failures degrade into a plausible but possibly wrong parent. The driver assumes the syscon compatible uniquely identifies the correct regmap.

## `sources/bpf-next/drivers/clk/imx/clk-imx1.c`
Purpose: i.MX1 CCM clock tree initialization, creating a fixed/mux/divider/gate hierarchy and registering it as a onecell provider. `mx1_clocks_init_dt()` is early-init only.
Dependencies/integration: uses many generic i.MX helper constructors from the local `clk.h` (not shown here), plus `dt-bindings/clock/imx1-clock.h`. It also registers `cpu0`-related clocks indirectly via naming conventions.
Risks/study notes: hard-coded legacy base addresses and IRQ constants are present but only the DT-mapped CCM base is used in this file. The topology is compact and a useful baseline for older i.MX CCM patterns.

## `sources/bpf-next/drivers/clk/imx/clk-imx25.c`
Purpose: large i.MX25 clock tree definition covering PLLs, bus clocks, sixteen peripheral clock selectors/dividers, and a dense gate matrix. `_mx25_clocks_init()` programs policy defaults like GPT parent and `cko` source.
Dependencies/integration: depends on generic i.MX clock constructors, silicon revision helpers, and DT onecell registration. Many gates are named after functional blocks and bind to `CCM_CGCR*` bits.
Risks/study notes: the enum-based indexing is extensive, so alignment between enum order and `clk[]` assignments is critical. Several “reserved” comments indicate divergence from vendor kernels/hardware docs; those spots are likely trouble areas when reconciling downstream trees.

## `sources/bpf-next/drivers/clk/imx/clk-imx27.c`
Purpose: i.MX27 clock tree initialization with revision-dependent AHB/IPG and CPU divider behavior, multiple PLL/mux/divider stages, and a very broad peripheral gate matrix. `_mx27_clocks_init()` is parameterized by reference-clock frequency.
Dependencies/integration: uses generic i.MX helper constructors plus silicon revision detection. DT init optionally discovers the oscillator frequency from a compatible fixed-clock node before mapping the CCM block.
Risks/study notes: revision checks materially change topology, not just rates, so debugging must know the silicon revision. Many gates are plain `ipg`/`ahb` wrappers with clock names embedded in consumers, making name consistency important.

## `sources/bpf-next/drivers/clk/imx/clk-imx31.c`
Purpose: i.MX31 clock tree bring-up, building PLL roots, muxed/derived bus/peripheral clocks, and CGR-based gates using `imx_clk_gate2()`. `_mx31_clocks_init()` also sets some default parents and enables critical support clocks.
Dependencies/integration: uses SoC revision helpers, common i.MX constructors, and registers a onecell DT provider. Consumers include CPU, USB, CSI, SDHC, UART, and IPU domains.
Risks/study notes: some clocks are enabled temporarily or permanently for boot/runtime reasons (`emi_gate`, `iim_gate`), which encodes assumptions outside pure topology. There is no explicit error handling during construction; missing registrations would surface later through `imx_check_clocks()`.

## `sources/bpf-next/drivers/clk/imx/clk-imx35.c`
Purpose: i.MX35 clock tree with more complex derived ARM/AHB/HSP relationships based on a consumer selection table and runtime arm-rate-dependent HSP divisors. It then builds peripheral mux/divider chains and many `gate2` gates.
Dependencies/integration: uses direct `ioremap()` of a fixed CCM base rather than DT mapping inside `_mx35_clocks_init()`, then exposes the resulting tree through DT in `mx35_clocks_init_dt()`. It also enables several clocks needed for boot and subsystem access.
Risks/study notes: the `clk_consumer` and `hsp_div_*` tables encode hardware-specific derivation rules; illegal selector values only log errors and fall back heuristically. This file mixes platform policy with topology more than most others, so it is both clock tree and boot quirk code.
