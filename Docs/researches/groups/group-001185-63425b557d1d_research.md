## `sources/bpf-next/drivers/clk/stm32/clk-stm32-core.c`
- Purpose: shared RCC clock framework for newer STM32 drivers. It initializes resets/clocks from `stm32_rcc_match_data`, exposes a onecell clock provider, and implements reusable `clk_ops` for mux, gate, divider, and composite clocks.
- Important symbols:
  - `stm32_rcc_init()` is the main entry point: `of_match_node()` lookup, then `stm32_rcc_reset_init()`, then `stm32_rcc_clock_init()`.
  - `stm32_rcc_clock_init()` allocates `clk_hw_onecell_data`, pre-fills missing slots with `ERR_PTR(-ENOENT)`, optionally skips secure clocks via `check_security`, then registers each `clock_config`.
  - Low-level helpers `stm32_mux_*`, `stm32_gate_*`, `stm32_divider_*` directly read/write RCC MMIO registers.
  - Exported ops tables: `clk_stm32_mux_ops`, `clk_stm32_gate_ops`, `clk_stm32_divider_ops`, `clk_stm32_composite_ops`.
  - Registration wrappers `clk_stm32_*_register()` bind predeclared clock objects to `base`, `lock`, and shared `clock_data`, then call `devm_clk_hw_register()`.
- Dependencies/configuration: depends on Linux common clock framework (`clk-provider` helpers like `divider_get_val`, `divider_determine_rate`, `clk_hw_reparent`), device tree matching, MMIO accessors, and reset support from `reset-stm32.h`. A single global spinlock `rlock` serializes register updates.
- Integration role: this is the reusable backend consumed by `clk-stm32mp13.c`, `clk-stm32mp21.c`, and `clk-stm32mp25.c`; those files mainly provide tables and static clock objects, while this file supplies behavior.
- Risks:
  - `stm32_gate_endisable()` uses software refcounts `gate_cpt[]`; wrong sharing metadata or missed paths can desynchronize software count vs hardware state.
  - Safe-mux logic only moves to position 0 (`MUX_SAFE_POSITION`) and assumes that slot is truly safe.
  - `clk_stm32_divider_set_rate()` and composite equivalent return `rate` when divider is absent; this is nonstandard but intentional “no-op”.
  - Multi-mux reparenting is manual and only triggered through `set_parent`; external hardware changes would not propagate.
- Study notes: the key design is “static topology in SoC file + generic runtime ops here.” Follow composite enable/disable paths carefully; they combine gating, safe mux parking, divider programming, and shared-parent synchronization.

## `sources/bpf-next/drivers/clk/stm32/clk-stm32-core.h`
- Purpose: shared type/macro definitions for the generic STM32 RCC clock framework.
- Important symbols:
  - Hardware metadata structs: `stm32_mux_cfg`, `stm32_gate_cfg`, `stm32_div_cfg`, `stm32_composite_cfg`.
  - Registration descriptor `struct clock_config` ties a binding ID, security ID, concrete clock object, and registration callback together.
  - Runtime shared data `struct clk_stm32_clock_data` holds gate counters, gate/mux/divider tables, and optional `is_multi_mux()` callback.
  - SoC match descriptor `struct stm32_rcc_match_data` carries clock/reset tables plus `check_security`.
  - Runtime clock object types: `clk_stm32_mux`, `clk_stm32_gate`, `clk_stm32_div`, `clk_stm32_composite`.
- Dependencies/configuration: relies on Linux `clk-provider.h`; reset linkage comes through forward-declared `clk_stm32_reset_data`.
- Integration role: SoC drivers populate static instances of these structs and use helper macros `STM32_*_CFG` to build `clock_config` tables in a compact way.
- Risks:
  - `NO_ID` is `0xFFFFFFFF` while subcomponent sentinels are `0xFFFF`; callers must choose the right sentinel width.
  - `sec_id` is an untyped `int`; SoC files overload it for different security schemes.
  - `u32 *table` in `stm32_mux_cfg` is mutable-looking though used as configuration.
- Study notes: this header defines the abstraction boundary: SoC files describe clocks declaratively, core code interprets those tables.

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp1.c`
- Purpose: older STM32MP1-specific RCC clock driver with its own clock framework, predating the generic `clk-stm32-core.*` layer.
- Important symbols/configuration:
  - Large register-offset block defines RCC layout for MP1.
  - Parent arrays (`*_src`, `ref*`, `cpu_src`, etc.) encode mux topologies visible to the clock framework.
  - Local `struct clock_config`, `gate_cfg`, `mux_cfg`, `div_cfg`, and composite wrappers are MP1-specific and separate from the generic header.
  - Specialized behavior:
    - `mp1_gate_clk_ops` handles set/clear-style gates.
    - `mp1_mgate_clk_ops` shares one hardware gate among multiple logical clocks via `stm32_mgate.flag`.
    - `clk_mmux_ops` keeps multiple logical clocks reparented together when they share one mux.
    - `pll_ops` implement MP1 PLL enable/status/rate logic, including fractional mode.
    - `timer_ker_ops` derives timer kernel rates from APB prescaler and `TIMPRE`.
    - `rtc_div_clk_ops` only applies divider logic when RTC parent is `ck_hse`.
  - `stm32mp1_clock_cfg[]` is the main topology table, created through many macros.
  - `stm32mp1_clock_secured[]` plus `stm32_check_security()` skip secure-only clocks on the non-secure compatible.
- Dependencies: Linux common clock framework, DT bindings `stm32mp1-clks.h`, reset support, platform driver plumbing.
- Integration role: standalone platform driver `stm32mp1_rcc`; it maps RCC MMIO, registers reset controller, registers clocks, and exposes providers. Unlike later SoCs, it does not use `clk-stm32-core.c`.
- Risks:
  - Multiple custom mini-frameworks (`mgate`, `mmux`, local composite code) make MP1 behavior diverge from newer STM32 drivers.
  - `stm32mp1_rcc_clocks_remove()` removes providers from child nodes, while init registers provider on `dev_of_node(dev)`; cleanup asymmetry is notable.
  - PLL enable busy-waits with hardcoded timeout/`udelay`; failures surface only as nonzero return from enable.
  - Security filtering is table-driven and static; any mismatch with hardware security policy would silently hide or expose clocks incorrectly.
- Study notes: this file is useful as the “legacy implementation” baseline. Compare it with `clk-stm32-core.c` to see how MP13/MP21/MP25 later generalized shared concepts like mux sync and gate handling.

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp13.c`
- Purpose: STM32MP13 RCC driver built on the generic `clk-stm32-core` layer; it contributes static metadata tables and predeclared clock objects for this SoC.
- Important symbols/configuration:
  - Enumerations `enum_gate_cfg`, `enum_div_cfg`, `enum_mux_cfg`, and `security_clk` define indices into shared tables.
  - Static config tables:
    - `stm32mp13_gates[]` describe offsets/bit positions, with many set/clear gates via `RCC_CLR_OFFSET`.
    - `stm32mp13_dividers[]` and `stm32mp13_muxes[]` describe register fields; some muxes are flagged `MUX_SAFE`.
    - `stm32mp13_security[]` maps `sec_id` values to RCC security status bits.
  - Many `static struct clk_stm32_gate` and `static struct clk_stm32_composite` objects use `CLK_HW_INIT*` macros; the actual binding to MMIO happens later in core registration.
  - `stm32mp13_clock_cfg[]` is the declarative manifest mapping DT binding IDs to those objects via `STM32_*_CFG`.
  - `stm32mp13_clock_is_provided_by_secure()` reads RCC security bits to skip clocks owned by secure world.
  - Shared-mux handling:
    - `struct multi_mux` table `stm32_mp13_multi_mux[]`
    - `stm32mp13_is_multi_mux()` returns the sibling clock sharing the same hardware mux.
- Dependencies: generic core/reset code, DT binding `stm32mp13-clks.h`, RCC register definitions from `stm32mp13_rcc.h`, platform device ioremap.
- Integration role: supplies `stm32_rcc_init()` with `stm32mp13_data`, including clock tables, gate counters, reset description, and security callback.
- Risks:
  - `STM32MP1_RESET_ID_MASK`/`STM32MP1_LAST_CLK` names are reused in MP13, which is harmless but confusing.
  - `tzpc` clock object uses `GATE_TZC`; naming vs gate index looks inconsistent and needs care during review.
  - Shared muxes rely on `is_multi_mux()` for logical reparenting; if a shared mux is omitted from `stm32_mp13_multi_mux[]`, sibling clocks can become logically stale.
  - Safe mux behavior assumes index 0 is safe for FMC/QSPI/SDMMC.
- Study notes: MP13 is the cleanest example of the generic framework in use: static gate/mux/div tables + static clock objects + one `clock_config` array.

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp21.c`
- Purpose: STM32MP21 RCC driver on top of the generic core, with stronger security/firewall integration and mostly gate-only clocks tied to indexed parent clocks.
- Important symbols/configuration:
  - Parent indices enum models upstream clocks/interconnect clocks (`HSE`, `FLEXGEN_*`, `ICN_*`, `TIMG*`).
  - `stm32mp21_muxes[]` and `stm32mp21_gates[]` define only mux/gate metadata; no divider table is present in `clk_stm32_clock_data`.
  - Numerous `clk_stm32_gate` objects model bus and kernel clocks separately, often sharing the same gate ID but different parent indices.
  - Composites are only used where a real mux is exposed (`ADC`, `USB2PHY`, `DTS`, `MCO`).
  - Security machinery:
    - `stm32_rcc_get_access()` checks RCC security/CID/semaphore registers.
    - `stm32mp21_check_security()` either grants firewall access via `stm32_firewall_grant_access_by_id()` for `SEC_RIFSC` IDs or checks RCC access bits directly.
  - `stm32mp21_reset_cfg[]` maps reset IDs to RCC registers/bits, including special set/clear-style watchdog kernel resets.
- Dependencies: generic clock/reset framework, `stm32_firewall_device`, DT binding headers for clocks/resets, SoC RCC register header.
- Integration role: `stm32mp21_data` wires clock tables, reset tables, gate count storage, and security callback into the shared `stm32_rcc_init()` path.
- Risks:
  - Many logical clocks share a single gate ID; correctness depends on `gate_cpt[]` reference counting in the core layer.
  - Access control is nuanced: secure bit, CID filter mode, semaphore mode, and optional firewall all affect visibility. Misinterpreting `sec_id` values would drop clocks entirely.
  - MCO security IDs (`MP21_RIF_RCC_MCO1/2`) are direct integers, unlike `SEC_RIFSC()`-encoded values; reviewers need to distinguish those cases.
- Study notes: MP21 shows how the generic core scales to a clock tree driven mostly by indexed parent clocks rather than named parent strings, and how security policy can become as important as topology.

## `sources/bpf-next/drivers/clk/stm32/clk-stm32mp25.c`
- Purpose: STM32MP25 RCC driver, structurally similar to MP21 but with a broader peripheral set (DSI/LVDS/GPU/USB3/ETH switch/etc.) and firewall access acquired once at probe time.
- Important symbols/configuration:
  - Parent index enum is larger than MP21 and includes display/video-specific sources plus `PLL3` and `DSI_TXBYTE`.
  - `stm32mp25_muxes[]` cover ADC, DSI/LVDS, DTS, MCO, USB PHY, and USB3/PCIe PHY selection.
  - `stm32mp25_gates[]` is extensive and uses mostly local RCC gate bits rather than APB set/clear banks.
  - Clock objects follow the same pattern: many bus/kernel gates plus composites for muxed endpoints (`ck_ker_adc*`, `ck_ker_usb*`, DSI/LVDS, MCO, DTS).
  - DSI lane-byte clock is notable: `dsiblane_src[]` uses one parent by fixed index and one parent by direct `clk_hw` pointer to `ck_ker_ltdc.hw`.
  - `stm32mp25_check_security()` reuses the MP21 RCC access logic, but firewall access uses a global `firewall` populated once in probe; `-ENODEV` from firewall lookup is treated as “assume access”.
  - `stm32mp25_reset_cfg[]` maps a very large reset space, including paired DLL resets and various multimedia/USB/PCIe blocks.
- Dependencies: same core/reset/firewall stack as MP21, plus MP25-specific RCC and DT binding headers.
- Integration role: another data-only frontend for `stm32_rcc_init()`, with probe additionally performing `stm32_firewall_get_firewall()`.
- Risks:
  - There appears to be a likely typo: `CK_MCO2` is registered with security ID `MP25_RIF_RCC_MCO1` instead of `MP25_RIF_RCC_MCO2`.
  - Global `firewall` state is process-wide for this driver file; fine for one device instance, but notable.
  - Some clocks share gate IDs while representing different functional outputs, so core gate refcount correctness is critical.
  - Mixed parent specification styles (`.index`, `.hw`) increase review surface for dependency cycles and registration order.
- Study notes: MP25 is the richest example of the generic framework handling modern SoC complexity. It is also the best place to inspect for table mistakes because most of the logic is declarative.

## `sources/bpf-next/drivers/clk/stm32/reset-stm32.c`
- Purpose: generic STM32 RCC reset-controller implementation used by the clock drivers.
- Important symbols:
  - `struct stm32_reset_data` stores MMIO base, optional clear offset, optional explicit reset line table, and embedded `reset_controller_dev`.
  - `stm32_get_reset_line()` either derives reset location from flat ID numbering (`bank = id / 32`) or looks up an explicit `reset_lines[]` entry.
  - `stm32_reset_update()` is the core assert/deassert path:
    - for set/clear-style registers, writes a single bit to set or clear address;
    - otherwise does locked read-modify-write.
  - `stm32_reset_status()` reads the raw bit.
  - `stm32_rcc_reset_init()` allocates controller state, fills `rcdev`, and registers it.
- Dependencies: Linux reset controller framework, MMIO accessors, spinlocks, and metadata from `reset-stm32.h`.
- Integration role: invoked by `stm32_rcc_init()` before clock registration so each RCC driver exposes reset lines from the same MMIO block.
- Risks:
  - Allocation uses plain `kzalloc_obj()` and registration uses non-devm `reset_controller_register()`; there is no visible unregister/free path in this subset.
  - If `reset_lines` is absent, derived addressing assumes dense 32-bit reset banks.
  - `status()` reads the set register bit directly even for set/clear designs; that is only correct if the set register is also readable as state.
- Study notes: reset support is intentionally small; the main variation point is whether a SoC supplies explicit `reset_lines[]` or uses implicit bit numbering.

## `sources/bpf-next/drivers/clk/stm32/reset-stm32.h`
- Purpose: header for the generic STM32 reset controller.
- Important symbols:
  - `struct stm32_reset_cfg`: per-reset register offset, bit index, and whether the reset uses set/clear semantics.
  - `struct clk_stm32_reset_data`: per-SoC reset description passed into `stm32_rcc_reset_init()`, including optional `reset_lines[]`, count, and `clear_offset`.
  - `stm32_rcc_reset_init()` declaration.
- Dependencies/configuration: expects Linux reset framework types to be visible from includers; this header itself does not include them.
- Integration role: SoC RCC drivers fill `clk_stm32_reset_data` and optionally `stm32_reset_cfg` tables; `clk-stm32-core.c`/`clk-stm32mp1.c` call the init function.
- Risks:
  - `ops` exists in `clk_stm32_reset_data` but is unused by `reset-stm32.c`; it may be vestigial or reserved for future extension.
  - Minimal includes mean consumers must already have compatible type declarations in scope.
- Study notes: the reset API surface is much smaller than the clock API; most SoC-specific complexity lives in the table data, not code.
