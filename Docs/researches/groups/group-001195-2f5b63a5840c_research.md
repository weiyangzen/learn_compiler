## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier.h`
Defines the Uniphier clock description ABI used by SoC-specific tables and registration helpers. `enum uniphier_clk_type` plus `struct uniphier_clk_data` model five clock kinds (`CPUGEAR`, fixed factor/rate, gate, mux) with per-type payloads in a union; parent limits are hard-capped by `UNIPHIER_CLK_CPUGEAR_MAX_PARENTS` and `UNIPHIER_CLK_MUX_MAX_PARENTS`. The `UNIPHIER_CLK_*` macros are table constructors for static manifests, and the `extern` arrays expose board/SoC clock tables to implementation files. Risks/study notes: the interface is data-driven and compact, but the macro API relies on callers supplying consistent `num_parents`, mask/value tables, and `idx` semantics; this header alone does not show lifetime/termination rules for the exported arrays.

## `sources/bpf-next/drivers/clk/ux500/Makefile`
Build manifest for Ux500 clocks. It always builds PRCC, PRCMU, sysctrl clock primitives, the PRCC reset controller, the U8500 DT clock definition file, and the ABX500 PMIC clock driver (`obj-y`). Integration note: this directory is structured as a small clock subsystem with reusable helpers (`clk-*.c`) and platform assembly files (`u8500_of_clk.c`, `abx500-clk.c`).

## `sources/bpf-next/drivers/clk/ux500/abx500-clk.c`
Implements the AB8500/AB8505 PMIC clock provider as a platform driver registered at `arch_initcall()`. `ab8500_reg_clks()` enables SWAT via `ab8500_sysctrl_set()`, instantiates six clocks with `clk_reg_sysctrl_gate*()` / `clk_reg_sysctrl_set_parent()`, stores them in `ab8500_clks[]`, and exports them with `of_clk_add_provider()` using `clk_onecell_data`. Dependencies are the AB8500 sysctrl MFD APIs, DT compatible `"stericsson,ab8500-clk"`, and helpers from local `clk.h`. Risks/study notes: per-clock registration return values are not individually checked before publication, provider teardown is absent, and `MODULE_AUTHOR` is missing a closing `>` in the string.

## `sources/bpf-next/drivers/clk/ux500/clk-prcc.c`
Implements PRCC peripheral/kernel gate clocks by directly programming PRCC MMIO registers. `struct clk_prcc` stores mapped base, bitmask (`cg_sel`), and a software `is_enabled` flag; `clk_prcc_pclk_*` and `clk_prcc_kclk_*` write enable/disable registers and busy-wait on status for enables. `clk_reg_prcc()` is the common registrar used by `clk_reg_prcc_pclk()` and `clk_reg_prcc_kclk()`. Dependencies are generic clk provider APIs and raw `ioremap()`/`readl()`/`writel()`. Risks/study notes: `is_enabled` is initialized to `1` without reading hardware, disable paths do not poll for completion, there is no unregister/release path for the `ioremap()`, and all registration failures collapse to `-ENOMEM` even when the real cause differs.

## `sources/bpf-next/drivers/clk/ux500/clk-prcmu.c`
Wraps PRCMU-managed clocks and external `clkout` sources into common clock framework objects. `struct clk_prcmu` models clocks controlled through firmware-like APIs (`prcmu_request_clock`, `prcmu_set_clock_rate`, QoS/OPP helpers), while `struct clk_prcmu_clkout` models externally routed clock outputs with source selection and divider state. Multiple `clk_ops` variants encode policy differences: scalable clocks, gate-only clocks, rate-only clocks, and versions that first request APE OPP or APE voltage before enabling. Risks/study notes: registration failure also normalizes to `-ENOMEM`; OPP bookkeeping is stateful and local to the clock instance, so error paths matter; `clkout` IDs are name-derived (`clkout1`/`clkout2`), which is simple but brittle.

## `sources/bpf-next/drivers/clk/ux500/clk-sysctrl.c`
Implements AB8500 sysctrl-backed gate/fixed-rate/parent-switch clocks. `struct clk_sysctrl` stores per-parent register triplets (`reg_sel`, `reg_mask`, `reg_bits`), fixed rate, enable delay, and cached parent index. `clk_sysctrl_prepare()` sets the enable bits and optionally sleeps, `clk_sysctrl_unprepare()` clears them, and `clk_sysctrl_set_parent()` performs a best-effort transactional switch by clearing old bits and restoring them on failure. Dependencies are AB8500 sysctrl MFD calls and devm-managed clk registration. Risks/study notes: parent index starts at 0 without reading hardware, fixed-rate clocks ignore `parent_rate`, and only up to four parents are supported.

## `sources/bpf-next/drivers/clk/ux500/clk.h`
Shared local header for Ux500 clock helpers. It exposes constructor-style registration functions for PRCC, PRCMU, PRCMU clkout, and sysctrl-backed clocks; it is the glue between helper implementations and platform assembly files such as `u8500_of_clk.c` and `abx500-clk.c`. Study note: function signatures show the design split clearly: PRCC uses physical MMIO bases, PRCMU uses logical clock IDs, and sysctrl uses per-register bitfield descriptions.

## `sources/bpf-next/drivers/clk/ux500/prcc.h`
Tiny shared constants header for PRCC indexing. It defines six logical peripheral clusters, 32 peripherals per cluster, and `enum clkrst_index` that compensates for missing `CLKRST4`. Integration role: both the clock and reset sides use this numbering scheme to map DT arguments/IDs onto sparse hardware blocks.

## `sources/bpf-next/drivers/clk/ux500/reset-prcc.c`
Implements a PRCC reset controller where reset lines are active low and arranged in sparse PRCC blocks. `PRCC_RESET_LINE(prcc_num, bit)` flattens a `(cluster, bit)` tuple into a reset ID; `u8500_prcc_reset_*` assert/deassert/reset lines by writing SET/CLEAR registers, and `u8500_prcc_reset_xlate()` validates two-cell DT specifiers. `u8500_prcc_reset_init()` remaps each CLKRST block and registers `reset_controller_dev`. Risks/study notes: `u8500_prcc_reset_base()` can return `NULL`, but callers do not guard against it; init logs remap failures but still registers the controller; `status()` inverts the status bit because reset is active low.

## `sources/bpf-next/drivers/clk/ux500/reset-prcc.h`
Declares the U8500 PRCC reset controller state: `struct u8500_prcc_reset` holds a `reset_controller_dev`, physical bases per sparse cluster, and remapped bases. It depends on `CLKRST_MAX` from `prcc.h` and exports `u8500_prcc_reset_init()`. Study note: this is a minimal state carrier; all policy lives in `reset-prcc.c`.

## `sources/bpf-next/drivers/clk/ux500/u8500_of_clk.c`
Main DT-based clock topology builder for U8500. It allocates/reset-controller state, discovers PRCC base addresses from `of_address_to_resource()`, registers a large PRCMU clock tree, fixed clocks (`rtc32k`, `smp_twd`), then enumerates PRCC P-clocks and K-clocks into sparse two-cell lookup tables. Child DT nodes named `"prcmu-clock"`, `"clkout-clock"`, `"prcc-periph-clock"`, `"prcc-kernel-clock"`, `"rtc32k-clock"`, `"smp-twd-clock"`, and `"prcc-reset-controller"` each get a provider or reset-controller hookup. Risks/study notes: this file is table-heavy and integration-critical; most individual registrations are not checked for `IS_ERR()`, `rstc` is heap-allocated and effectively leaked for lifetime use, and provider naming/order must match DT consumers exactly.

## `sources/bpf-next/drivers/clk/versatile/Kconfig`
Configuration menu for ARM reference-design clock drivers. `CLK_ICST`, `CLK_SP810`, and `CLK_VEXPRESS_OSC` gate the ICST VCO wrapper, SP810 timer clock muxes, and VExpress oscillator driver respectively, with architecture-oriented defaults and `REGMAP_MMIO`/`VEXPRESS_CONFIG` selects where needed. Integration note: this menu is platform-specific rather than generic common-clk infrastructure.

## `sources/bpf-next/drivers/clk/versatile/Makefile`
Build rules for Versatile/reference-design clock code. `CLK_ICST` pulls in the ICST math core and wrappers, `CONFIG_INTEGRATOR_IMPD1` adds IM-PD1 support, `CLK_SP810` adds SP810 mux clocks, and `CLK_VEXPRESS_OSC` adds the regmap-backed VExpress oscillator driver. Study note: the split between `icst.o`, `clk-icst.o`, and platform binding files matches reusable math vs hardware binding layers.

## `sources/bpf-next/drivers/clk/versatile/clk-icst.c`
Generic ICST clock wrapper bridging ARM reference-board VCO registers into common clk operations. `struct clk_icst` stores a regmap, VCO/lock register offsets, cloned ICST parameters, cached rate, and `enum icst_control_type`; `vco_get()`/`vco_set()` encode several board-specific register layouts, while `icst_recalc_rate()`, `icst_determine_rate()`, and `icst_set_rate()` delegate math to `icst.c`. The OF path (`of_syscon_icst_setup`) binds specific compatibles to parameter sets and control types, gets the parent syscon regmap, and registers a simple DT clock provider. Risks/study notes: several control types have special rounding/clamping rules, the Integrator/AP system-rate clamp appears to set `5000000` for the upper limit branch even though the comment says 50 MHz, and `name = kasprintf("%pOFP", np)` is never freed on success.

## `sources/bpf-next/drivers/clk/versatile/clk-icst.h`
Public interface for the ICST wrapper. It defines `enum icst_control_type`, `struct clk_icst_desc` (params plus VCO/lock offsets), and exports `icst_clk_register()` / `icst_clk_setup()`. Integration role: platform drivers supply only the parameter descriptor and control style; the generic code handles rate math and programming.

## `sources/bpf-next/drivers/clk/versatile/clk-impd1.c`
Platform driver for the ARM Integrator/IM-PD1 system controller’s two VCOs. It defines two `icst_params`/`clk_icst_desc` pairs, resolves the parent syscon regmap, detects child compatibles `"arm,impd1-vco1"` and `"arm,impd1-vco2"`, and registers each as an ICST clock provider. Dependencies are `syscon_node_to_regmap()`, ICST helpers, and child DT enumeration in `integrator_impd1_clk_probe()`. Study note: this file is mostly binding/assembly glue; failures are localized per child and stop probing.

## `sources/bpf-next/drivers/clk/versatile/clk-sp810.c`
Implements SP810 timer clock muxes exposed as four separate clocks. Each `clk_sp810_timerclken` reads/writes `SCCTRL` bits to choose between two parents, guarded by a spinlock in shared `struct clk_sp810`; the provider returns a timer clock by one-cell index. Integration role: early DT init via `CLK_OF_DECLARE` for `"arm,sp810"`. Risks/study notes: deprecated DTs without `assigned-clock-parents` are force-programmed to the 1 MHz parent before registration, no cleanup exists for the `of_iomap()` or registered clocks, and the generated names depend on a static `instance` counter.

## `sources/bpf-next/drivers/clk/versatile/clk-versatile.c`
Early-init clock glue for Integrator and Versatile core-module auxiliary oscillators. It caches a shared `cm_base` mapping from the parent node, then `cm_osc_setup()` registers an ICST clock using either `cm_auxosc_desc` or `versatile_auxosc_desc`. Dependencies are ICST helper registration and `CLK_OF_DECLARE` compatibles. Study note: this file is intentionally thin; most hardware behavior is inherited from `clk-icst.c`.

## `sources/bpf-next/drivers/clk/versatile/clk-vexpress-osc.c`
Regmap-backed oscillator driver for Versatile Express configuration-backed OSC devices. `struct vexpress_osc` stores a config regmap and min/max frequency limits; rates are read/written directly at reg offset `0`, and `freq-range` constrains `determine_rate()` plus `clk_hw_set_rate_range()`. Integration is a standard platform driver for compatible `"arm,vexpress-osc"` using `devm_regmap_init_vexpress_config()` and `devm_of_clk_add_hw_provider()`. Risks/study notes: hardware locking/validation beyond min/max is delegated to the underlying config interface.

## `sources/bpf-next/drivers/clk/versatile/icst.c`
Pure math/support code for ICST307/ICST525 devices. It exports the chip-specific `s2div` and `idx2s` tables, `icst_hz()` to compute output frequency from VCO settings, and `icst_hz_to_vco()` to search for the closest valid divider tuple within the parameter constraints. Integration role: reusable numeric backend for `clk-icst.c` and board wrappers. Study note: the search is exhaustive but small, and returns a fallback initialized from max divisors if nothing valid is found.

## `sources/bpf-next/drivers/clk/versatile/icst.h`
Header for ICST math structures and constants. `struct icst_params` describes reference clock and legal divider/VCO ranges, `struct icst_vco` is the register-level tuple, and constants define ICST307/ICST525 VCO envelopes with exported lookup arrays. This is the numeric contract shared by the generic ICST wrapper and board-specific descriptors.

## `sources/bpf-next/drivers/clk/visconti/Kconfig`
Single bool option enabling Toshiba Visconti5 clock controller support. It depends on `ARCH_VISCONTI || COMPILE_TEST` and defaults on for native builds. Integration role: gates the entire Visconti clock/reset subtree.

## `sources/bpf-next/drivers/clk/visconti/Makefile`
Always builds the Visconti core clock, PLL, and reset helper code plus TMPV770x-specific PLL and clock-controller descriptors when the directory is enabled. The structure is similar to other SoC clock subsystems: reusable core helpers and one SoC assembly file.

## `sources/bpf-next/drivers/clk/visconti/clkc-tmpv770x.c`
TMPV770x-specific clock/reset topology definition file. It declares parent sets, fixed-factor clocks, multiple gate tables, and the matching reset metadata array, then `visconti_clk_probe()` initializes a `visconti_clk_provider`, registers a reset controller, registers fixed clocks, and installs three sets of gates before exposing a onecell provider. Dependencies are DT bindings for clock/reset IDs, generic Visconti `clkc.*` and `reset.*`, and a syscon regmap. Risks/study notes: register tables are the authoritative ABI here; comments show some unfinished tuning (`//FIX!!`, commented-out flags), and any mismatch between gate table `rs_id` and `clk_reset_data[]` would silently miswire resets.

## `sources/bpf-next/drivers/clk/visconti/clkc.c`
Core Visconti gate-clock implementation. `struct visconti_clk_gate` uses regmap offsets for clock on/off and associated reset on/off metadata; `visconti_clk_register_gates()` first creates per-gate fixed-factor divider clocks (`<name>_div`) then wraps them with gate clocks registered via `visconti_clk_register_gate()`. `visconti_init_clk()` allocates a flexible onecell provider and pre-fills all entries with `ERR_PTR(-ENOENT)`. Risks/study notes: reset-related fields are stored in the gate object but unused by current clk ops, `rs_idx = -1` is assigned to `u8` when `NO_RESET`, and disable status is checked with an extra reg read under the same spinlock path.

## `sources/bpf-next/drivers/clk/visconti/clkc.h`
Shared Visconti clock-controller types. It defines the provider container, static gate/fixed-clock table shapes, runtime gate state, prototypes for provider init and gate registration, and `NO_RESET`. Integration role: SoC description files like `clkc-tmpv770x.c` are mostly declarative data using these structures.

## `sources/bpf-next/drivers/clk/visconti/pll-tmpv770x.c`
TMPV770x-specific PLL topology. It defines per-PLL supported rate tables with the `VISCONTI_PLL_RATE()` macro, then `tmpv770x_setup_plls()` maps the register block, creates a PLL provider, inserts three fixed-rate pseudo-PLLs (`pipll1`, `pidnnpll`, `pietherpll`), and registers programmable PLLs from `pll_info[]`. Integration is early DT init via `CLK_OF_DECLARE("toshiba,tmpv7708-pipllct")`. Study note: only four PLLs are programmable in this file; the others are published as immutable fixed-rate clocks.

## `sources/bpf-next/drivers/clk/visconti/pll.c`
Programmable PLL core for Visconti. `struct visconti_pll` wraps a register base, spinlock, copied rate table, and onecell provider context; rate calculation and lookup are table-driven rather than formula-driven. Enable/disable sequences manipulate `PLL_CONF_REG`, `PLL_CTRL_REG`, bypass, and microsecond delays, while `set_rate` writes frac/int/refdiv/postdiv registers from the selected rate-table entry. Risks/study notes: `memcmp()` in `visconti_get_pll_rate_from_data()` compares all fields except the leading `rate`, which is compact but layout-sensitive; `kmemdup_array()` failure only triggers `WARN` and does not abort cleanly before later use.

## `sources/bpf-next/drivers/clk/visconti/pll.h`
Header for Visconti PLL descriptors and provider state. It defines the flexible provider object, the `VISCONTI_PLL_RATE()` initializer macro, runtime/config structures for rates and PLL definitions, and init/register prototypes. This is the contract between SoC-specific PLL tables and the generic `pll.c` implementation.

## `sources/bpf-next/drivers/clk/visconti/reset.c`
Generic reset-controller implementation for Visconti SoCs. It asserts/deasserts/reset lines by regmap bit updates on `rson_offset`/`rsoff_offset`, wraps them in `reset_control_ops`, and registers a devm reset controller bound to the device’s DT node. Risks/study notes: `status()` likely has a bug because it returns `!(reg & data->rs_idx)` instead of testing `BIT(data->rs_idx)`, so status interpretation is probably wrong except for `rs_idx == 0`.

## `sources/bpf-next/drivers/clk/visconti/reset.h`
Reset-controller type definitions for Visconti. `struct visconti_reset_data` is the static ABI (assert/deassert offsets and bit index), `struct visconti_reset` is the runtime container, and the file exports the generic ops and registration helper. Study note: this is shared by both reset-only users and clock gate descriptions that carry reset IDs.

## `sources/bpf-next/drivers/clk/x86/Kconfig`
Kconfig entry for the MaxLinear/Intel Lightning Mountain CGU driver. `CLK_LGM_CGU` requires OF and MMIO, selects `MFD_SYSCON` and `OF_EARLY_FLATTREE`, and is limited to x86 or compile-test. Integration note: it covers the three-source build set in the x86 Makefile (`clk-cgu.o`, `clk-cgu-pll.o`, `clk-lgm.o`).

## `sources/bpf-next/drivers/clk/x86/Makefile`
Build rules for x86 clock drivers. It conditionally builds AMD FCH, Intel LPSS/PMC Atom, and Lightning Mountain CGU components. Study note: this directory mixes board-controller style platform clocks and a full SoC clock-tree driver.

## `sources/bpf-next/drivers/clk/x86/clk-cgu-pll.c`
Implements Lightning Mountain PLL clocks. `lgm_pll_calc_rate()` computes `(prate * mult + prate * frac / 2^24) / div`; `lgm_pll_recalc_rate()` extracts multiplier/divider/fraction from two PLL registers, with `TYPE_LJPLL` applying an extra `div *= 4`. Enable/disable toggles bit 0 and polls for lock with `regmap_read_poll_timeout_atomic()`, while registration is descriptor-driven via `lgm_clk_register_plls()`. Risks/study notes: the same status bit is used for enable and readiness, no rate-setting path is provided, and the code treats the regmap pointer as `membase`.

## `sources/bpf-next/drivers/clk/x86/clk-cgu.c`
Core CGU branch-clock implementation for Lightning Mountain. It supports fixed-rate, mux, divider, fixed-factor, gate, and custom dual-divider (`ddiv`) clocks using local runtime structs and descriptor macros from `clk-cgu.h`. Registration functions optionally initialize hardware fields (`CLOCK_FLAG_VAL_INIT`), and `lgm_clk_register_branches()` dispatches by `enum lgm_clk_type`. Risks/study notes: `MUX_CLK_SW` stores a software-only parent selector in the struct instead of hardware, gates can intentionally publish `NULL` for firmware-owned clocks, and `lgm_clk_ddiv_*` has special 2.5 predivide handling that depends on a live hardware bit.

## `sources/bpf-next/drivers/clk/x86/clk-cgu.h`
Shared descriptor/runtime header for Lightning Mountain clocks. It defines runtime structs for mux/divider/ddiv/gate/pll clocks, provider state, branch/PLL/DDIV descriptor structures, registration macros (`LGM_PLL`, `LGM_DDIV`, `LGM_MUX`, `LGM_DIV`, `LGM_GATE`, `LGM_FIXED`, `LGM_FIXED_FACTOR`), flag bits, and inline regmap helpers. Study note: this header encodes the data-driven style of the LGM clock driver; SoC files mostly instantiate large static arrays with these macros.

## `sources/bpf-next/drivers/clk/x86/clk-fch.c`
AMD FCH platform clock driver with two behavior modes selected by CPU PCI ID. For supported IDs (`AMD_CPU_ID_ST`), it exposes 48 MHz and 25 MHz fixed parents, a mux selecting the auxiliary output source, and a gate named `oscout1`; otherwise it only exposes a 48 MHz gated output. Dependencies are platform data (`struct fch_clk_data`), root PCI enumeration, and common clkdev registration. Risks/study notes: `fch_clk_remove()` appears to invert the count logic when deciding how many clocks to unregister, so ST vs non-ST teardown may be wrong.

## `sources/bpf-next/drivers/clk/x86/clk-lgm.c`
Lightning Mountain top-level clock topology. It declares divider tables, parent sets, PLL descriptors, branch descriptors, and ddiv descriptors covering CPU, interconnect, storage, peripheral, and gate clocks, then `lgm_cgu_probe()` allocates a provider, gets the syscon regmap, registers PLLs, branches, DDIV clocks, and publishes them through `devm_of_clk_add_hw_provider()`. Study note: this file is the SoC clock manifest; semantic meaning is concentrated in static arrays rather than imperative code.

## `sources/bpf-next/drivers/clk/x86/clk-lpss-atom.c`
Very small Intel LPSS Atom clock provider. The probe allocates `lpss_clk_data`, registers a single 100 MHz fixed-rate `"lpss_clk"`, stores it as driver data, and returns. Integration role: this is a platform clock source for LPSS consumers rather than a full clock tree.

## `sources/bpf-next/drivers/clk/x86/clk-pmc-atom.c`
BayTrail/CherryTrail PMC platform-clock driver. It registers fixed parent clocks from platform data, then per-`PMC_CLK_NUM` mux/gate clocks backed by PMC registers, plus two clkdev aliases (`mclk`, `ether_clk`). `struct clk_plt` handles register updates under a per-clock spinlock; helpers translate hardware encoding to parent index/enabled state. Risks/study notes: parent names are heap-managed carefully, critical clocks can be auto-marked based on firmware-enabled state, and the design assumes platform data fully describes parent clocks and PMC base/register layout.

## `sources/bpf-next/drivers/clk/xilinx/Kconfig`
Two Kconfig options for Xilinx clock-related IP: `XILINX_VCU` for VCU isolation/PLL control and `COMMON_CLK_XLNX_CLKWZRD` for the Clocking Wizard IP. Both depend on OF/HAS_IOMEM constraints relevant to MMIO-backed programmable clock blocks; `XILINX_VCU` selects `REGMAP_MMIO`.

## `sources/bpf-next/drivers/clk/xilinx/Makefile`
Build manifest for Xilinx clock IP blocks. It ties `CONFIG_XILINX_VCU` to `xlnx_vcu.o` and `CONFIG_COMMON_CLK_XLNX_CLKWZRD` to `clk-xlnx-clock-wizard.o`. Study note: the directory is IP-core oriented, not SoC-topology oriented.

## `sources/bpf-next/drivers/clk/xilinx/clk-xlnx-clock-wizard.c`
Large driver for Xilinx Clocking Wizard and Versal Clock Wizard variants. `struct clk_wzrd` owns MMIO base, input/AXI clocks, internal helper clocks, suspend state, and output onecell data; `struct clk_wzrd_divider` tracks output/internal divider parameters. The file contains two main paths: classic wizard dynamic reconfiguration via fractional multiplier/divider registers and Versal-specific register formats/reconfiguration rules. `clk_wzrd_register_output_clocks()` builds either a direct single-output divider or an internal multiplier + divider tree plus one divider per output. Risks/study notes: the math/reconfiguration logic is dense and hardware-version sensitive, several paths directly poll lock bits before and after writes, and error tolerance is tight (`WZRD_MIN_ERR`, VCO limits, speed-grade notifier enforcing max input/AXI rates).

## `sources/bpf-next/drivers/clk/xilinx/xlnx_vcu.c`
VCU initialization and clock-provider driver. It handles reset/isolation through GPIO and a logicore/syscon regmap, registers a VCU PLL clock plus a required fixed `/2` post-divider, and exposes four leaf clocks (`ENC/DEC core/MCU`) each as mux+divider+gate chains between `pll_ref` and `vcu_pll_post`. `struct vcu_pll` implements PLL rate selection by choosing a feedback divider with configuration lookup in `xvcu_pll_cfg[]`; enable waits for lock and then clears bypass. Risks/study notes: `xvcu_register_pll_post()` enforces `CLKOUTDIV == 1` and fails otherwise, unregister order in `xvcu_clk_hw_unregister_leaf()` checks `divider` twice and may skip divider cleanup logic awkwardly, and clock provider setup is intertwined with hardware reset sequencing.

## `sources/bpf-next/drivers/clk/zynq/Makefile`
Simple build rules for Zynq PS7 clocks: `clkc.o` and `pll.o`. Integration note: `clkc.c` is the topology/binding side and depends on a separate PLL implementation file not shown here.

## `sources/bpf-next/drivers/clk/zynq/clkc.c`
Monolithic early-init clock-tree builder for Zynq PS7. It resolves the SLCR base from DT, defines many register aliases, then `zynq_clk_setup()` creates fixed `ps_clk`, three PLL muxes, CPU clocks, watchdog/DDR/DCI/peripheral clocks, FCLKs, GEM/CAN/DBG/APER clocks, and finally publishes a onecell provider. Much of the topology is hand-built with `clk_register_mux()`, `clk_register_divider()`, `clk_register_gate()`, and `clk_register_fixed_factor()`, with helper functions for FCLK and peripheral-clock registration. Risks/study notes: this code is highly imperative and DT-name dependent, uses `BUG()` on several failures, leaks many allocated strings/locks by design for boot lifetime, and assumes bootloader-configured debug clocks may need to remain enabled.
