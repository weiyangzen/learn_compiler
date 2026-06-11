## `sources/bpf-next/drivers/clk/bcm/clk-iproc-pll.c`
- Purpose: generic Broadcom iProc PLL/leaf-clock implementation for Common Clock Framework (CCF), handling PLL power/reset, VCO/NDIV/PDIV programming, rate calculation, and DT registration of one PLL root plus derived channel clocks.
- Important symbols/configuration: `struct iproc_pll`, `struct iproc_clk`, `pll_calc_param()`, `pll_set_rate()`, `iproc_pll_recalc_rate()`, `iproc_clk_set_rate()`, `iproc_pll_clk_setup()`. Flag-driven behavior comes from `iproc_pll_ctrl`/`iproc_clk_ctrl` and `IPROC_CLK_*` bits in the header. `kp_table`/`ref_freq_table` encode digital filter tuning by reference/VCO band.
- Dependencies: Linux CCF (`clk_hw`, `clk_ops`, providers), MMIO (`readl/writel`), DT helpers (`of_iomap`, `clock-output-names`), and control-layout metadata from `clk-iproc.h`.
- Integration role: reusable backend consumed by SoC-specific descriptor files like `clk-ns2.c`, `clk-nsp.c`, and `clk-sr.c`; those files provide register maps while this file provides the operational logic.
- Risks: heavy dependence on correct bitfield metadata; `bit_mask(width)`-based masking assumes sane widths; fractional-only fast path only checks lock + `ndiv_int` + `pdiv`; lock polling is fixed-delay (`LOCK_DELAY`); setup error path unregisters clocks/maps manually and is sensitive to probe ordering.
- Study notes: read this together with `clk-iproc.h` first; focus on the two layers separately: PLL root ops vs leaf MDIV ops. The most important control flow is `iproc_pll_set_rate()` -> `pll_set_rate()` -> reset/user-mode/VCO/NDIV/PDIV programming -> lock wait.

## `sources/bpf-next/drivers/clk/bcm/clk-iproc.h`
- Purpose: shared data model and flags for iProc PLL and derived-clock drivers.
- Important symbols/configuration: `IPROC_CLK_*` feature flags, `struct iproc_pll_vco_param`, `struct iproc_pll_ctrl`, `struct iproc_clk_ctrl`, and the nested register-description structs (`iproc_clk_reg_op`, `iproc_pll_reset_ctrl`, `iproc_pll_dig_filter_ctrl`, etc.). `bit_mask(width)` is the core local helper used throughout the implementation.
- Dependencies: Linux kernel/CCF/DT headers only; no logic besides declarations and macros.
- Integration role: ABI-like contract between the generic engine in `clk-iproc-pll.c` and SoC tables in `clk-ns2.c`, `clk-nsp.c`, `clk-sr.c`.
- Risks: `bit_mask(width)` uses `(1 << width) - 1`, so width values near word size would be unsafe; correctness relies entirely on SoC tables populating offsets/shifts/widths consistently.
- Study notes: treat this as the schema for every iProc clock descriptor. Understanding the flags explains most of the branches in `clk-iproc-pll.c`.

## `sources/bpf-next/drivers/clk/bcm/clk-kona-setup.c`
- Purpose: validation and setup/teardown layer for Broadcom Kona CCU clocks before handing them to CCF.
- Important symbols/configuration: validation helpers like `peri_clk_data_valid()`, `ccu_data_valid()`, `parent_process()`, `clk_sel_setup()`, `kona_clk_setup()`, and entrypoint `kona_dt_ccu_setup()`. Macros `selector_clear_exists()` and `trigger_clear_exists()` sanitize unused hardware description fields.
- Dependencies: `clk-kona.h` types/macros, DT resource parsing (`of_address_to_resource`), MMIO mapping, CCF registration/provider APIs.
- Integration role: front-end that turns statically described `ccu_data`/`kona_clk` arrays into registered clocks, after checking offsets, bit positions, field widths, trigger necessity, and parent selector mappings.
- Risks: validation mutates descriptors in place (e.g. clearing selector/trigger existence, freeing parent arrays); `parent_process()` uses static local pointers but returns heap allocations, so correctness depends on immediate consumption and teardown discipline; setup loop ignores individual `kona_clk_setup()` return values in `kona_dt_ccu_setup()`, deferring final health to `kona_ccu_init()`.
- Study notes: this file is about metadata hygiene, not runtime clock math. Read it before `clk-kona.c` if you want to understand what descriptor invariants the runtime code assumes.

## `sources/bpf-next/drivers/clk/bcm/clk-kona.c`
- Purpose: runtime implementation for Kona peripheral clocks and CCU policy/gate/divider/selector operations.
- Important symbols/configuration: low-level helpers `__ccu_read/__ccu_write`, write-access gating via `__ccu_write_enable()/disable()`, policy engine control, gate control (`__gate_commit`, `clk_gate()`), divider commit/rate math (`divider_read_scaled()`, `round_rate()`, `divider_write()`), selector commit (`selector_write()`), and `kona_peri_clk_ops`.
- Dependencies: `clk-kona.h` for the descriptor model and macros, Linux locking/MMIO/CCF utilities, `string_choices.h` for `str_enable_disable()`.
- Integration role: this is the execution engine for descriptors validated and registered by `clk-kona-setup.c`. It initializes hardware state in `kona_ccu_init()` and serves CCF callbacks afterward.
- Risks: many operations temporarily ungate clocks to push divider/selector changes; failures can leave hardware changed but software state rolled back best-effort only. Arithmetic relies on “scaled divisor” conventions and on `kona_dividers_valid()` preventing overflow. Protected-register writes must stay paired with the CCU lock.
- Study notes: the core abstraction is that dividers/selectors are cached in software (`scaled_div`, `clk_index`) and committed with gate+trigger choreography. The “policy engine” logic is a separate subsystem from normal rate changes.

## `sources/bpf-next/drivers/clk/bcm/clk-kona.h`
- Purpose: descriptor schema, flags, helper macros, and public setup/init declarations for the Kona clock subsystem.
- Important symbols/configuration: flag machinery (`FLAG_*`), existence/state predicates (`gate_exists`, `divider_exists`, `selector_exists`, etc.), descriptor structs (`bcm_clk_gate`, `bcm_clk_div`, `bcm_clk_sel`, `bcm_clk_trig`, `peri_clk_data`, `ccu_data`), and initialization macros like `HW_SW_GATE`, `DIVIDER`, `FRAC_DIVIDER`, `SELECTOR`, `TRIGGER`, `KONA_CLK`.
- Dependencies: CCF/kernel headers only.
- Integration role: shared contract between board/SoC CCU descriptions and the setup/runtime code in `clk-kona-setup.c` and `clk-kona.c`.
- Risks: the design encodes significant semantics in flags and sentinel values (`BAD_CLK_INDEX`, `BAD_SCALED_DIV_VALUE`, `BAD_CLK_NAME`); misuse can silently change behavior rather than fail at compile time.
- Study notes: this header is dense but foundational. The divider comments are especially useful because they explain the scaled-divisor math used later in `clk-kona.c`.

## `sources/bpf-next/drivers/clk/bcm/clk-ns2.c`
- Purpose: Northstar2 SoC-specific iProc PLL clock descriptions and DT hookup.
- Important symbols/configuration: static `iproc_pll_ctrl` descriptors (`genpll_scr`, `genpll_sw`, `lcpll_ddr`, `lcpll_ports`), per-channel `iproc_clk_ctrl` arrays, and `CLK_OF_DECLARE()` init hooks. Local macros (`REG_VAL`, `AON_VAL`, `RESET_VAL`, `DF_VAL`, `VCO_CTRL_VAL`, `ENABLE_VAL`) make descriptor tables readable.
- Dependencies: `clk-iproc.h`, DT clock binding IDs from `<dt-bindings/clock/bcm-ns2.h>`, generic implementation in `clk-iproc-pll.c`.
- Integration role: pure metadata layer; each compatible string maps a DT node to `iproc_pll_clk_setup()` with the appropriate register layout.
- Risks: comments note undefined `bypass_shift` on NS2 and force it to `0`; this is safe only because the generic code never uses it here. No VCO lookup tables are supplied, so runtime rate support is limited to what generic calc logic/flags allow.
- Study notes: use this as an example of how the iProc framework is specialized entirely through tables, with almost no executable logic.

## `sources/bpf-next/drivers/clk/bcm/clk-nsp.c`
- Purpose: NSP SoC clock descriptions for iProc arm PLL, GENPLL, and LCPLL0.
- Important symbols/configuration: `nsp_armpll_init()` delegates to `iproc_armpll_setup()`, while `genpll` and `lcpll0` use `iproc_pll_clk_setup()` with fractional NDIV and embedded power-control flags. Channel IDs come from `<dt-bindings/clock/bcm-nsp.h>`.
- Dependencies: `clk-iproc.h`, external `iproc_armpll_setup()` implementation, DT bindings, generic iProc PLL engine.
- Integration role: SoC metadata wrapper exposing compatible strings `brcm,nsp-armpll`, `brcm,nsp-genpll`, `brcm,nsp-lcpll0`.
- Risks: this file assumes the unseen ARMPLL helper handles its own registration and semantics; for the visible tables, correctness depends entirely on embedded-power and fractional-divider flag matching hardware.
- Study notes: compare with `clk-ns2.c` to see different iProc feature combinations: NSP uses `IPROC_CLK_PLL_HAS_NDIV_FRAC` and `IPROC_CLK_EMBED_PWRCTRL`, unlike NS2.

## `sources/bpf-next/drivers/clk/bcm/clk-raspberrypi.c`
- Purpose: firmware-backed CCF driver for Raspberry Pi clocks whose rates/states are controlled via mailbox firmware rather than direct register programming.
- Important symbols/configuration: `raspberrypi_clk_variant` policy table keyed by firmware clock IDs, mailbox wrapper `raspberrypi_clock_property()`, CCF ops `raspberrypi_firmware_clk_ops`, clock discovery via `RPI_FIRMWARE_GET_CLOCKS`, and probe/remove lifecycle.
- Dependencies: Raspberry Pi firmware interface (`rpi_firmware_property`, `devm_rpi_firmware_get`), platform driver framework, CCF, DT/provider APIs.
- Integration role: bridges firmware clock IDs into named CCF clocks, optionally exports some via `clkdev` (notably ARM clock as `"cpu0"`), and spawns a `raspberrypi-cpufreq` platform device.
- Risks: rate rounding is delegated to firmware while `determine_rate` is only heuristic; `unprepare` intentionally changes rate before disabling to force power savings because firmware “disable” is insufficient; discovery trusts firmware-provided IDs and parents but only exports selected variants.
- Study notes: the interesting part is policy, not clock math. Variant flags like `minimize`, `maximize`, `min_rate`, and `CLK_IS_CRITICAL` encode platform-specific safety/workaround behavior.

## `sources/bpf-next/drivers/clk/bcm/clk-sr.c`
- Purpose: Stingray/SR SoC-specific iProc PLL descriptions, mixing `CLK_OF_DECLARE` and platform-driver based registration.
- Important symbols/configuration: many `iproc_pll_ctrl`/`iproc_clk_ctrl` tables (`sr_genpll0/2/3/4/5`, `sr_lcpll0/1/pcie`), use of `IPROC_CLK_PLL_NEEDS_SW_CFG`, optional fractional NDIV, and `sr_clk_dt_ids`/`sr_clk_probe()`.
- Dependencies: `clk-iproc.h`, DT bindings from `<dt-bindings/clock/bcm-sr.h>`, generic iProc engine, platform driver core.
- Integration role: supplies hardware register maps to `iproc_pll_clk_setup()`. `sr_genpll3` is declared directly from OF; the rest are matched through a builtin platform driver.
- Risks: mixed registration styles imply DT integration differences across compatible strings; some channel descriptors omit `IPROC_CLK_AON`, so runtime disable is allowed and must match real hardware expectations.
- Study notes: useful for seeing the same generic iProc backend used through both early OF declarations and later platform probing.

## `sources/bpf-next/drivers/clk/berlin/Makefile`
- Purpose: build manifest for Marvell Berlin clock drivers.
- Important symbols/configuration: always builds `berlin2-avpll.o`, `berlin2-pll.o`, `berlin2-div.o`; conditionally builds `bg2.o` for `CONFIG_MACH_BERLIN_BG2` and `CONFIG_MACH_BERLIN_BG2CD`, and `bg2q.o` for `CONFIG_MACH_BERLIN_BG2Q`.
- Dependencies: Kbuild configuration symbols only.
- Integration role: shows layering: common Berlin clock primitives plus SoC registration files.
- Risks: none in code logic; the main study value is understanding object composition.
- Study notes: read this first to see file grouping before diving into Berlin implementations.

## `sources/bpf-next/drivers/clk/berlin/berlin2-avpll.c`
- Purpose: Berlin2 AVPLL implementation covering VCO clocks and per-channel derived clocks, including several SoC quirks.
- Important symbols/configuration: register/bit definitions for AVPLL control space, `struct berlin2_avpll_vco`, `struct berlin2_avpll_channel`, VCO ops (`*_is_enabled`, `*_recalc_rate`), channel rate calculation using `SYNC1/SYNC2` plus HDMI/AV1/AV2/AV3 divider stages, and quirk flags `BERLIN2_AVPLL_BIT_QUIRK` / `BERLIN2_AVPLL_SCRAMBLE_QUIRK`.
- Dependencies: CCF/MMIO/DT allocation helpers and the public declarations in `berlin2-avpll.h`.
- Integration role: reusable primitive used by `bg2.c` for registering AVPLL VCOs and the 8 channels behind each.
- Risks: many register layouts are special-cased by comments and flags; channel 8 bypasses some divider logic; divisor tables include repeated values (`div_av1`) and non-obvious semantics, so hardware docs or BSP comparison matter for validation.
- Study notes: the large header comment is essential. Study VCO and channel logic separately; the channel path is effectively a fixed-function divider pipeline with quirks.

## `sources/bpf-next/drivers/clk/berlin/berlin2-avpll.h`
- Purpose: public flags and registration prototypes for Berlin2 AVPLL clocks.
- Important symbols/configuration: `BERLIN2_AVPLL_BIT_QUIRK`, `BERLIN2_AVPLL_SCRAMBLE_QUIRK`, and the two registration functions for VCOs and channels.
- Dependencies: expects Linux `BIT()` and types from including C files; this header itself is minimal.
- Integration role: shared interface consumed by `bg2.c` and implemented by `berlin2-avpll.c`.
- Risks: no internal validation here; callers must pass valid base addresses/indexes/flags.
- Study notes: this header’s main value is naming the two quirks that explain several branches in `berlin2-avpll.c` and `bg2.c`.

## `sources/bpf-next/drivers/clk/berlin/berlin2-div.c`
- Purpose: composite clock implementation for Berlin2 divider/mux/gate cells that combine parent selection, divider bypass, fixed div-by-3 path, and gate control.
- Important symbols/configuration: `struct berlin2_div`, `clk_div[]` lookup, CCF sub-ops for gate/mux/rate, `berlin2_div_recalc_rate()`, and `berlin2_div_register()` using `clk_hw_register_composite()`.
- Dependencies: `berlin2-div.h`, CCF composite clock framework, MMIO, optional shared spinlock.
- Integration role: common Berlin building block used by `bg2.c` and `bg2q.c` to instantiate many fabric/peripheral clocks from register maps.
- Risks: only recalc/mux/gate are implemented, so clocks are observational rather than fully programmable; parent index 0 is reserved for PLL bypass semantics; locking is optional and caller-provided, so concurrent access safety depends on registration site.
- Study notes: the big ASCII-art comment is the model. The register map abstraction in `berlin2-div.h` is what makes many different cells share this single implementation.

## `sources/bpf-next/drivers/clk/berlin/berlin2-div.h`
- Purpose: map/descriptor definitions and helper macros for Berlin2 divider composite cells.
- Important symbols/configuration: `BERLIN2_DIV_HAS_GATE`, `BERLIN2_DIV_HAS_MUX`, `struct berlin2_div_map`, `struct berlin2_div_data`, and map-construction macros like `BERLIN2_PLL_SELECT`, `BERLIN2_DIV_SWITCH`, `BERLIN2_SINGLE_DIV`.
- Dependencies: only forward declaration of `struct clk_hw` plus Linux `BIT()`/`spinlock_t` types from includers.
- Integration role: metadata contract between SoC description files and `berlin2-div.c`.
- Risks: purely declarative; offset/shift mismatches will misprogram shared composite logic with no compile-time guard.
- Study notes: `BERLIN2_SINGLE_DIV()` is especially useful because it captures the common “all bits in one register” layout seen in later SoC tables.

## `sources/bpf-next/drivers/clk/berlin/berlin2-pll.c`
- Purpose: simple Berlin2 PLL read-only rate calculator and registrar.
- Important symbols/configuration: `struct berlin2_pll`, register constants `SPLL_CTRL*`, formula in `berlin2_pll_recalc_rate()` using `fbdiv`, `rfdiv`, `vcodivsel`, and `map->mult`, and `berlin2_pll_register()`.
- Dependencies: `berlin2-pll.h`, MMIO, CCF, 64-bit division helpers.
- Integration role: shared PLL primitive used by `bg2.c` and `bg2q.c` for SYSPLL/MEMPLL/CPUPLL-style clocks.
- Risks: division tables come from `berlin2_pll_map`; bad `rfdiv`/`vcodiv` values are clamped only with warnings and fallback `1`, which avoids faults but can hide hardware/config problems.
- Study notes: very small file; the key is the map-driven divisor lookup rather than any dynamic control.

## `sources/bpf-next/drivers/clk/berlin/berlin2-pll.h`
- Purpose: public map schema and registration prototype for Berlin2 PLLs.
- Important symbols/configuration: `struct berlin2_pll_map` (`vcodiv[16]`, `mult`, field shifts) and `berlin2_pll_register()`.
- Dependencies: none beyond basic kernel types from includers.
- Integration role: descriptor contract between SoC-specific PLL tables and `berlin2-pll.c`.
- Risks: the `vcodiv` table is trusted verbatim; zeros have special warning/fallback behavior in the implementation.
- Study notes: read alongside the rate formula in `berlin2-pll.c`; each map encodes a specific SoC register layout and divider decode.

## `sources/bpf-next/drivers/clk/berlin/bg2.c`
- Purpose: full clock tree registration for Marvell Berlin2/BG2/BG2CD global clocks.
- Important symbols/configuration: register offsets, local clock-name enum/string table, `bg2_pll_map`, divider descriptors `bg2_divs`, gate descriptors `bg2_gates`, and `berlin2_clock_setup()` registered with `CLK_OF_DECLARE`.
- Dependencies: Berlin common primitives (`berlin2-avpll`, `berlin2-div`, `berlin2-pll`, `common.h`), DT bindings from `<dt-bindings/clock/berlin2.h>`, MMIO/CCF/OF APIs.
- Integration role: instantiates PLLs, AVPLL VCO/channels, bypass muxes, higher-level muxes, divider cells, gate cells, and a fixed-factor `twd` clock, then exposes them as a onecell provider.
- Risks: some clock relationships are explicitly incomplete/assumed in comments (`audio_fast_pll`, `video0_pll`, etc.); error handling mostly bails out with `iounmap()` but does not unregister partially created clocks; global mutable `clk_names[]` is rewritten based on DT-resolved parent names.
- Study notes: this is the Berlin2 composition file. The divider/gate tables are the key artifact; the executable code mostly loops over them to register the tree.

## `sources/bpf-next/drivers/clk/berlin/bg2q.c`
- Purpose: Berlin2Q/BG2Q global clock registration using the common Berlin PLL/divider helpers.
- Important symbols/configuration: `bg2q_pll_map`, `bg2q_divs`, `bg2q_gates`, separate `cpupll_base`, fixed-factor `cpu` and `twd` clocks, and `berlin2q_clock_setup()` via `CLK_OF_DECLARE`.
- Dependencies: `berlin2-div.h`, `berlin2-pll.h`, `common.h`, DT bindings from `<dt-bindings/clock/berlin2q.h>`.
- Integration role: similar to `bg2.c` but simpler: SYSPLL and CPU PLL only, no AVPLL implementation yet, then divider/gate registration and provider exposure.
- Risks: file explicitly contains TODOs for AVPLL support and reference clock bypass switches, so the modeled clock tree is incomplete. As in `bg2.c`, failure cleanup only unmaps MMIO.
- Study notes: compare against `bg2.c` to see which subsystems were carried over and which are unimplemented for BG2Q.

## `sources/bpf-next/drivers/clk/berlin/common.h`
- Purpose: tiny shared header for Berlin SoC registration files.
- Important symbols/configuration: `struct berlin2_gate_data` with `name`, `parent_name`, `bit_idx`, and `flags`.
- Dependencies: basic kernel types from includers.
- Integration role: common table entry type used by `bg2.c` and `bg2q.c` when bulk-registering simple gate clocks.
- Risks: none beyond descriptor correctness.
- Study notes: small but clarifies how Berlin SoC files separate complex divider cells from plain gate-only leaves.

## `sources/bpf-next/drivers/clk/clk-apple-nco.c`
- Purpose: CCF driver for Apple NCO (numerically controlled oscillator) clock channels, modeling a hardware fractional divider based on a phase accumulator and LFSR-encoded coarse divisor.
- Important symbols/configuration: channel register layout (`REG_CTRL`, `REG_DIV`, `REG_INC1`, `REG_INC2`, `REG_ACCINIT`), translation tables in `struct applnco_tables`, LFSR constants, `applnco_div_translate()` / inverse, and channel ops for set/recalc/determine/enable/disable.
- Dependencies: CCF, platform/OF APIs, spinlocks, bitfield helpers, 64-bit math.
- Integration role: probe maps one MMIO region containing multiple evenly spaced NCO channels, builds shared divisor translation tables, registers one CCF clock per channel, and exposes them through a onecell provider.
- Risks: rate programming uses integer formulas and rejects divisors outside a hardware-specific range; `recalc_rate()` returns 0 for unsupported accumulator cases; inferred hardware theory is explicitly “postulated,” so maintainers should validate against hardware behavior carefully.
- Study notes: the top comment is essential. The non-obvious part is that `REG_DIV` is not a linear coarse divisor encoding; the LFSR tables are central to understanding set/recalc behavior.

## `sources/bpf-next/drivers/clk/clk-asm9260.c`
- Purpose: early OF clock-controller setup for the Alphascale ASM9260, registering PLL, muxes, gates, and dividers from a single MMIO block.
- Important symbols/configuration: large register-offset list, descriptor tables `asm9260_div_clks`, `asm9260_mux_gates`, `asm9260_ahb_gates`, mux parent-data arrays and `three_mux_table`, and `asm9260_acc_init()` via `CLK_OF_DECLARE`.
- Dependencies: CCF OF registration helpers, direct MMIO mapping, DT binding IDs from `alphascale,asm9260.h`.
- Integration role: creates a fixed-rate PLL clock from `HW_SYSPLLCTRL`, muxes for main/UART/I2S/WDT/CLKOUT paths, UEN-backed gates, numerous dividers, then AHB peripheral gates, and publishes a onecell provider.
- Risks: error path only unmaps base after partial registration; several mux-gate descriptors have `idx = 0` because they are not inserted into `clk_data`, so they exist only by name; one divider entry uses `"i2s0_gate"` as parent for `i2s1s_div`, which may be intentional or may deserve scrutiny.
- Study notes: this file is more table-driven than algorithmic. Distinguish three registration categories: internal helper clocks not exported in `clk_data`, exported divider clocks, and exported AHB gates.

## `sources/bpf-next/drivers/clk/clk-axi-clkgen.c`
- Purpose: Analog Devices AXI clock generator driver for MMCM-based programmable clocks, including rate search, DRP register access, and optional parent muxing.
- Important symbols/configuration: MMCM register constants, `struct axi_clkgen_limits`, parameter search in `axi_clkgen_calc_params()`, divider encoding in `axi_clkgen_calc_clk_params()`, DRP access helpers (`axi_clkgen_mmcm_read/write`), `axi_clkgen_set_rate()`, and FPGA-family/speed-based limit detection in `axi_clkgen_setup_limits()`.
- Dependencies: ADI AXI common registers/macros, CCF, platform/OF APIs, MMIO, module framework.
- Integration role: wraps an AXI pcore as a single programmable CCF clock with up to two real clock parents plus optional AXI bus clock. It also introspects FPGA technology/speed to select safe VCO/PFD limits.
- Risks: parameter search is brute-force and hardware-limit sensitive; MMCM writes assume DRP busy polling is sufficient and do not explicitly re-enable after rate changes beyond reset control; parent-count handling includes legacy DT compatibility paths that can be misconfigured.
- Study notes: focus on three layers: rate search, MMCM register encoding, and probe-time capability detection. Fractional mode is handled by shifting search precision (`fract_shift`).

## `sources/bpf-next/drivers/clk/clk-axm5516.c`
- Purpose: Axxia AXM5516 clock provider implementing read-only PLL clocks, read-only dividers, and read-only muxes over a regmap-backed register space.
- Important symbols/configuration: common `struct axxia_clk`, specialized `axxia_pllclk`, `axxia_divclk`, `axxia_clkmux`, static clock instances with embedded `clk_init_data`, lookup table `axmclk_clocks[]`, and probe path that assigns a shared regmap then registers every clock.
- Dependencies: platform driver core, regmap MMIO backend, CCF, DT binding IDs from `lsi,axm5516-clks.h`.
- Integration role: exports a fixed set of named clocks via `devm_of_clk_add_hw_provider()` and `of_clk_axmclk_get()`, keyed by binding indices.
- Risks: no setters are implemented, so these are observational clocks only; parent arrays for some muxes intentionally duplicate divided parents to represent hardware encoding; all clock objects are static globals, so the driver assumes a single instance.
- Study notes: this file is structurally simple. The most relevant detail is that embedded `clk_init_data` lives in static initializers, unlike many drivers that build init data dynamically at probe time.

## `sources/bpf-next/drivers/clk/clk-bd718x7.c`
- Purpose: PMIC 32 kHz output clock driver for several ROHM BD718xx/BD72720 chips, exposing a single firmware-independent gate-like clock.
- Important symbols/configuration: chip-specific register constants (`BD71815_REG_OUT32K`, etc.), `struct bd718xx_clk`, `bd71837_clk_set()`, simple prepare/unprepare/is_prepared ops, and `bd71837_clk_probe()` selecting register/mask by `platform_device_id`.
- Dependencies: ROHM MFD/regmap infrastructure, platform driver core, CCF/OF clock provider APIs.
- Integration role: obtains parent regmap from the PMIC parent device, registers one child clock named `"bd718xx-32k-out"` (or DT override), and exposes it to DT consumers.
- Risks: naming is historical (`bd71837_*`) but the driver handles multiple chips; enable path writes `0xffffffff` masked by `regmap_update_bits()`, which is fine but stylistically broad; all behavior depends on the platform device ID table rather than OF matching in this file.
- Study notes: minimal driver. The key thing to remember is that it is a PMIC-controlled output gate, not a programmable-rate clock.
