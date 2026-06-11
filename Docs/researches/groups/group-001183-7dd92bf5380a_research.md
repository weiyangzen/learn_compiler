## `sources/bpf-next/drivers/clk/spear/spear3xx_clock.c`
- Purpose: SoC-specific clock tree bring-up for SPEAr3xx, registering fixed-rate, fixed-factor, mux, divider, gate, aux, GPT, and PLL clocks against MMIO control blocks and binding them to device IDs via `clkdev`.
- Important symbols/config: large register/bitfield macro set over `misc_base` and `soc_config_base`; rate tables `pll_rtbl`, `aux_rtbl`, `gpt_rtbl`; parent arrays such as `uart0_parents`, `gen2_3_parents`, `ddr_parents`; per-SoC init helpers `spear300_clk_init`, `spear310_clk_init`, `spear320_clk_init`; top-level `spear3xx_clk_init`.
- Dependencies: Linux common clock framework APIs plus SPEAr-specific helpers from `"clk.h"`/`<linux/clk/spear.h>` such as `clk_register_vco_pll`, `clk_register_aux`, and `clk_register_gpt`; DT machine matching via `of_machine_is_compatible`.
- Integration role: establishes the base oscillators and derived internal buses first, then peripheral/root clocks, then conditionally adds board-family-specific clocks and lookup aliases used by legacy platform devices.
- Risks: registration paths do not check most return values; `clk_set_parent()` calls for some SPEAr320 UART muxes are unchecked; the file is tightly coupled to hard-coded device names/addresses and machine compatibles; rate tables assume PLL1-centric operating points.
- Study notes: the `ras_*` clocks act as gated distribution roots for other consumers; SPEAr320 adds many muxed peripheral parents in `soc_config_base`, while SPEAr300/310 mainly add fixed-factor aliases.

## `sources/bpf-next/drivers/clk/spear/spear6xx_clock.c`
- Purpose: SPEAr6xx clock-tree registration, structurally similar to SPEAr3xx but with a smaller family-specific surface and a different peripheral map.
- Important symbols/config: register macros over `misc_base`; tables `pll_rtbl`, `aux_rtbl`, `gpt_rtbl`; parent arrays for `clcd`, `uart`, `firda`, `gpt*`, and `ddr`; single entrypoint `spear6xx_clk_init`.
- Dependencies: same SPEAr-specific clock helper layer as SPEAr3xx plus generic CCF registration functions and `clkdev` aliasing.
- Integration role: builds oscillator, PLL/VCO, bus, UART/FIRDA/CLCD/GPT, USB, AHB/APB, and peripheral gates so platform drivers can resolve clocks by name.
- Risks: visible naming inconsistency where `pll3_clk` is registered with parent `"osc_24m_clk"` even though this file creates `"osc_30m_clk"`; `GPT1_CLK_ENB` and `GPT2_CLK_ENB` both map to bit `11`; no systematic error handling for failed registrations or reg operations.
- Study notes: unlike SPEAr3xx there is no `ras_*` subtree here; shared GPT0/1 synthetic clock and split GPT2/GPT3 synths are the key timer-specific shape.

## `sources/bpf-next/drivers/clk/sprd/Kconfig`
- Purpose: Kconfig entrypoint for Spreadtrum/Unisoc common clock support and SoC-specific clock drivers.
- Important symbols/config: `SPRD_COMMON_CLK` selects `REGMAP_MMIO`; SoC toggles are `SPRD_SC9860_CLK`, `SPRD_SC9863A_CLK`, and `SPRD_UMS512_CLK`, each gated by `ARM64 && ARCH_SPRD` or `COMPILE_TEST`.
- Dependencies: depends on architecture symbols and the regmap MMIO subsystem.
- Integration role: controls whether the shared helper objects and per-SoC drivers are built into the kernel or modules.
- Risks: only SC9863A and UMS512 carry help text; the menu structure assumes all SoC drivers sit behind `SPRD_COMMON_CLK`.
- Study notes: `default ARCH_SPRD` makes the common layer auto-enable on native builds, while per-SoC entries default on only for matching ARM64 SPRD platforms.

## `sources/bpf-next/drivers/clk/sprd/Makefile`
- Purpose: build wiring for the Spreadtrum clock subsystem.
- Important symbols/config: `clk-sprd.o` aggregates `common.o`, `gate.o`, `mux.o`, `div.o`, `composite.o`, and `pll.o`; per-SoC objects are `sc9860-clk.o`, `sc9863a-clk.o`, and `ums512-clk.o`.
- Dependencies: keyed directly off the Kconfig symbols from `Kconfig`.
- Integration role: separates reusable clock primitives from SoC description files.
- Risks: none in logic; the file assumes every enabled SoC driver can link against the common aggregate object.
- Study notes: the object split matches the code organization exactly: primitives in reusable files, topology tables in SoC files.

## `sources/bpf-next/drivers/clk/sprd/common.c`
- Purpose: shared infrastructure for attaching a `regmap` to Spreadtrum clock descriptors and registering all `clk_hw` instances with the clock framework.
- Important symbols/config: `sprdclk_regmap_config`; helper `sprd_clk_set_regmap`; exported APIs `sprd_clk_regmap_init()` and `sprd_clk_probe()`.
- Dependencies: syscon/regmap, OF helpers, platform resource mapping, and `clk_hw_onecell` provider registration.
- Integration role: every SoC driver uses `sprd_clk_regmap_init()` in probe to obtain MMIO or syscon-backed access, then `sprd_clk_probe()` to register the descriptor’s clocks and publish them to DT consumers.
- Risks: regmap read/write failures after initialization are not tracked here; `sprd_clk_set_regmap()` only patches `desc->clk_clks`, so purely fixed clocks must already be self-contained; the parent-syscon detection expression is compact and subtle.
- Study notes: the code supports three backend layouts: explicit `sprd,syscon` phandle, syscon parent node, or direct MMIO resource.

## `sources/bpf-next/drivers/clk/sprd/common.h`
- Purpose: common data model for Spreadtrum clock blocks.
- Important symbols/config: `struct sprd_clk_common` embeds `regmap`, register offset, and `clk_hw`; `struct sprd_clk_desc` groups mutable clock objects and exported `clk_hw_onecell_data`; `hw_to_sprd_clk_common()` helper.
- Dependencies: generic `clk-provider`, OF platform helpers, and regmap types.
- Integration role: this header is the base abstraction consumed by gate/div/mux/composite/pll implementations and by SoC descriptor tables.
- Risks: `num_clk_clks` is `unsigned long` while registration loops use `int` elsewhere; no explicit locking field, so synchronization is delegated to regmap/CCF design.
- Study notes: the separation between `clk_clks` and `hw_clks` matters: only the former gets `regmap` backfilled during probe.

## `sources/bpf-next/drivers/clk/sprd/composite.c`
- Purpose: clock ops for combined mux+divider clocks.
- Important symbols/config: `sprd_comp_determine_rate`, `sprd_comp_recalc_rate`, `sprd_comp_set_rate`, `sprd_comp_get_parent`, `sprd_comp_set_parent`; exported `sprd_comp_ops`.
- Dependencies: divider helper logic from `div.c` and mux helper logic from `mux.c`, plus generic `divider_determine_rate()`.
- Integration role: backs the many `SPRD_COMP_CLK*` macro instances in SoC files where one register contains both source select and post-divider state.
- Risks: no enable/disable ops, so composites are rate/parent controls only; locking and error propagation are delegated to lower helpers.
- Study notes: rate determination ignores any custom divider table and uses width-only arithmetic, matching the simple internal divider model.

## `sources/bpf-next/drivers/clk/sprd/composite.h`
- Purpose: data structure and instantiation macros for Spreadtrum composite clocks.
- Important symbols/config: `struct sprd_comp` combines `sprd_mux_ssel`, `sprd_div_internal`, and `sprd_clk_common`; macro families `SPRD_COMP_CLK*`; `hw_to_sprd_comp()`.
- Dependencies: common, mux, and divider headers.
- Integration role: lets SoC files declare large static clock inventories with minimal boilerplate and without hand-writing `clk_init_data`.
- Risks: macro-heavy initialization hides register layout details and can make parent table / bitfield mismatches hard to audit.
- Study notes: `_DATA` variants use `CLK_HW_INIT_PARENTS_DATA`, allowing parent specification through `struct clk_parent_data` instead of plain strings.

## `sources/bpf-next/drivers/clk/sprd/div.c`
- Purpose: divider clock ops plus reusable helpers for clocks that contain divider fields.
- Important symbols/config: exported helpers `sprd_div_helper_recalc_rate()` and `sprd_div_helper_set_rate()`; local ops `sprd_div_determine_rate`, `sprd_div_recalc_rate`, `sprd_div_set_rate`; exported `sprd_div_ops`.
- Dependencies: generic divider helpers in the CCF and regmap-backed register access.
- Integration role: used directly for divider-only clocks and indirectly by composite clocks.
- Risks: read/modify/write sequences ignore regmap return codes; no explicit serialization around concurrent bitfield updates; `set_rate` always returns `0` unless memory/register access faults are hidden inside regmap.
- Study notes: divider values are interpreted as raw bitfields with no custom table or one-based adjustment flags.

## `sources/bpf-next/drivers/clk/sprd/div.h`
- Purpose: divider metadata definitions and declaration macros.
- Important symbols/config: `struct sprd_div_internal`, `struct sprd_div`, `_SPRD_DIV_CLK`, `SPRD_DIV_CLK*` macro families, `hw_to_sprd_div()`, exported helper prototypes.
- Dependencies: `common.h`.
- Integration role: provides a uniform way for SoC files to describe either stand-alone dividers or divider subfields embedded inside composite clocks.
- Risks: only shift/width/offset are modeled, so uncommon divider encodings need separate code rather than this helper.
- Study notes: `_offset` allows divider bits to live in a register adjacent to the main clock control register, which the composite macros also exploit.

## `sources/bpf-next/drivers/clk/sprd/gate.c`
- Purpose: gate clock ops for normal read/modify/write gates, set/clear gates, and PLL gates that require post-enable delay.
- Important symbols/config: internal togglers `clk_gate_toggle()` and `clk_sc_gate_toggle()`; ops sets `sprd_gate_ops`, `sprd_sc_gate_ops`, `sprd_pll_sc_gate_ops`; `sprd_gate_is_enabled()`.
- Dependencies: regmap, generic `clk-provider`, and `udelay()`.
- Integration role: underpins the very large number of `*_eb`, `*_gate`, and PLL-gate clocks in the SoC description files.
- Risks: standard gates use unsynchronized read/modify/write; `is_enabled()` depends on parent power state for `SPRD_GATE_NON_AON` gates and otherwise blindly reads the register; no regmap error handling.
- Study notes: set/clear gates assume a three-register layout at `base`, `base + sc_offset`, and `base + 2*sc_offset`, which is central to many SPRD gate tables.

## `sources/bpf-next/drivers/clk/sprd/gate.h`
- Purpose: gate clock structures, flags, and macro constructors.
- Important symbols/config: `struct sprd_gate`; custom flag `SPRD_GATE_NON_AON`; extensive macro families for normal/set-clear gates, PLL gates, HW-parent variants, FW-name variants, and optional enable delays.
- Dependencies: `common.h`.
- Integration role: the macro layer is what makes the SoC files mostly declarative despite very large clock inventories.
- Risks: two different flag namespaces are packed into `sprd_gate->flags`, so callers must supply the right combination; macro sprawl raises audit cost.
- Study notes: choose `_HW`, `_FW_NAME`, or plain variants based on whether the parent is another local `clk_hw`, a firmware-provided name, or a simple string.

## `sources/bpf-next/drivers/clk/sprd/mux.c`
- Purpose: mux clock ops and helper routines.
- Important symbols/config: exported helpers `sprd_mux_helper_get_parent()` and `sprd_mux_helper_set_parent()`; local ops `sprd_mux_get_parent`, `sprd_mux_set_parent`; exported `sprd_mux_ops`.
- Dependencies: regmap, generic mux rate selection via `__clk_mux_determine_rate`, and common clock types.
- Integration role: backs stand-alone mux clocks and the mux half of composite clocks.
- Risks: table-based decode assumes the table is ordered and represents register ranges monotonically; read/write errors are ignored; write path performs a plain read/modify/write.
- Study notes: unlike Linux `clk_mux` tables that often do exact mapping, this helper maps an encoded value into a parent slot by range scan when `table` is present.

## `sources/bpf-next/drivers/clk/sprd/mux.h`
- Purpose: mux metadata and declaration macros.
- Important symbols/config: `struct sprd_mux_ssel`, `struct sprd_mux`, `_SPRD_MUX_CLK`, `SPRD_MUX_CLK*` macro families, `hw_to_sprd_mux()`, helper prototypes.
- Dependencies: `common.h`.
- Integration role: standardizes how SoC files encode parent lists, select-bit positions, and optional translation tables.
- Risks: only shift/width/table are modeled, so exotic register semantics must be handled elsewhere.
- Study notes: `_DATA` variants are important in newer SoC files because they let parents be expressed as `clk_parent_data` pointing at local `clk_hw` objects or firmware names.

## `sources/bpf-next/drivers/clk/sprd/pll.c`
- Purpose: programmable PLL implementation for Spreadtrum clocks, including multi-register factor extraction, rate calculation, and rate programming.
- Important symbols/config: factor access macros (`pindex`, `pshift`, `pmask`, `pinternal_*`); low-level IO helpers `sprd_pll_read()`/`sprd_pll_write()`; rate helpers `pll_get_refin()`, `pll_get_ibias()`, `_sprd_pll_recalc_rate()`, `_sprd_pll_set_rate()`; exported `sprd_pll_ops`.
- Dependencies: regmap, delay helpers, memory allocation, and generic clock math helpers like `DIV_ROUND_CLOSEST_ULL`.
- Integration role: all SoC PLL descriptors in the SC9860/SC9863A files rely on this code to interpret per-PLL bitfield tables and expose dynamic rate changes through the CCF.
- Risks: `sprd_pll_determine_rate()` is effectively a stub returning `0`; most regmap failures are ignored or only weakly checked; the setter performs complex arithmetic with hardware-specific assumptions about `refin`, `fvco`, and sigma-delta fields; parent rate argument is largely informational.
- Study notes: the bitfield table is flattened across `regs_num` 32-bit registers by using absolute bit positions, which is the key trick that makes one generic PLL engine support many hardware layouts.

## `sources/bpf-next/drivers/clk/sprd/pll.h`
- Purpose: PLL data structures, factor enums, and constructor macros.
- Important symbols/config: `struct reg_cfg`, `struct clk_bit_field`, factor enum from `PLL_LOCK_DONE` through `PLL_POSTDIV`, `struct sprd_pll`, and macro families `SPRD_PLL_WITH_ITABLE_*`, `SPRD_PLL_FW_NAME`, `SPRD_PLL_HW`.
- Dependencies: `common.h`.
- Integration role: lets SoC files declare PLLs by describing register count, ibias thresholds, factor bitfield layout, delay, and FVCO/postdiv behavior.
- Risks: the design assumes all supported PLLs fit the same N/NINT/KINT/IBIAS style model; incorrect factor tables would silently miscompute rates.
- Study notes: `fflag` plus `fvco` encode whether post-divider logic flips above or below a threshold, which matters for SC9860/SC9863A PLL variants.

## `sources/bpf-next/drivers/clk/sprd/sc9860-clk.c`
- Purpose: full clock topology description for the Spreadtrum SC9860, spanning PMU gates, PLLs, AP/AON domains, multimedia blocks, and bus/peripheral gate controls.
- Important symbols/config: heavy use of `SPRD_*` declaration macros; descriptor groups such as `sc9860_pmu_gate_desc`, `sc9860_pll_desc`, `sc9860_ap_clk_desc`, `sc9860_aon_prediv_desc`, `sc9860_*_gate_desc`; OF match table `sprd_sc9860_clk_ids`; probe flow `sc9860_clk_probe()`.
- Dependencies: shared Spreadtrum helpers in `common/composite/div/gate/mux/pll`, DT bindings from `sprd,sc9860-clk.h`, and platform-driver OF probing.
- Integration role: each compatible string corresponds to a separate hardware clock controller region and exports a `clk_hw_onecell_data` block for DT consumers; the file also encodes internal parent-child relationships across those regions by name.
- Risks: the file is extremely table-dense and fragile to naming mismatches; visible parent-name inconsistencies exist, such as `"clk-twpll-128m"`/`"clk-twpll-153m6"` in `ca53_ts_parents` while nearby clocks use `"twpll-128m"` naming, and `"ext-rc0-100m"` vs `"ext-rco-100m"` spellings; no per-clock registration error handling beyond shared probe; some gate arrays use duplicated or similar names that are hard to audit.
- Study notes: the structure is repetitive but systematic: declare clocks, collect `sprd_clk_common *` arrays for regmap backfill, populate indexed `clk_hw_onecell_data`, wrap in `sprd_clk_desc`, then map compatible strings to descriptors. Following one domain end-to-end, such as `aon-prediv` or `cam-gate`, is the fastest way to understand the pattern.

## `sources/bpf-next/drivers/clk/sprd/sc9863a-clk.c`
- Purpose: Unisoc SC9863A clock topology, split across PMU gates, analog PLL islands, AON/AP/MM domains, and AP/AON gate banks using the shared SPRD clock framework.
- Important symbols/config: PLL-gate macros like `SPRD_PLL_SC_GATE_CLK_FW_NAME`; multiple descriptor groups (`sc9863a_pmu_gate_desc`, `*_pll_desc`, `*_aon_clk_desc`, `*_gate_desc`); OF match table `sprd_sc9863a_clk_ids`; `sc9863a_clk_probe()`.
- Dependencies: same shared SPRD helper stack as SC9860, plus DT bindings from `sprd,sc9863a-clk.h`; this file leans heavily on `_DATA` macros and `struct clk_parent_data` for local-`hw` parent references.
- Integration role: models the SoC as many independently probed clock controllers, with some controllers exporting roots and others exporting mux/div/gate consumers that reference those roots through `clk_parent_data` or firmware names.
- Risks: several visible inconsistencies deserve scrutiny: derived clocks named `dpll1_*` are instantiated from `&dpll0.common.hw`; corresponding onecell indices are named `CLK_DPLL0_*`; `[CLK_GNU_EB] = &gpu_eb.common.hw` looks like a likely typo in either binding or use; the file depends heavily on exact firmware-parent names and domain separation, so naming drift would break resolution.
- Study notes: compared with SC9860, this driver uses newer CCF patterns (`CLK_FIXED_FACTOR_HW`, `clk_parent_data`, `_HW`/`_FW_NAME` macros) and cleaner cross-controller parent references. The large AON section is the central nexus: it hosts many root/mux clocks that later gate blocks depend on.
