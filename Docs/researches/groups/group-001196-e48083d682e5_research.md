## `sources/bpf-next/drivers/clk/zynq/pll.c`
- Purpose/integration: legacy Zynq PLL `clk_hw` provider using direct MMIO, registered via `clk_register_zynq_pll()`. It depends on the common clock framework, `linux/clk/zynq.h`, raw register access, and a shared `spinlock_t`.
- Key points/risks/study notes: `zynq_pll_determine_rate()` clamps `fbdiv` to `PLL_FBDIV_MIN..MAX` (13..66); `recalc_rate()` reads `PLLCTRL_FBDIV`; enable/disable manipulate `RESET` and `PWRDWN`. Main risk is `zynq_pll_enable()` busy-waiting on `pll_status` with no timeout while holding the spinlock, which can hang hard if lock never arrives.

## `sources/bpf-next/drivers/clk/zynqmp/Kconfig`
- Purpose/integration: introduces `COMMON_CLK_ZYNQMP`, the Kconfig switch for ZynqMP UltraScale+ clock-controller support, with `ZYNQMP_FIRMWARE || COMPILE_TEST` dependency and default enable when firmware support exists.
- Key points/risks/study notes: the help text makes PMU firmware a runtime dependency. In this subset, study it together with the local `Makefile`, because the visible build gate there uses `CONFIG_ARCH_ZYNQMP`, not `CONFIG_COMMON_CLK_ZYNQMP`.

## `sources/bpf-next/drivers/clk/zynqmp/Makefile`
- Purpose/integration: builds the ZynqMP clock stack objects: `pll.o`, `clk-gate-zynqmp.o`, `divider.o`, `clk-mux-zynqmp.o`, and `clkc.o`.
- Key points/risks/study notes: compilation is keyed on `CONFIG_ARCH_ZYNQMP`, so the visible build path is architecture-driven rather than directly tied to the local Kconfig symbol. `clkc.o` is the top-level enumerator; the others are topology-node implementations.

## `sources/bpf-next/drivers/clk/zynqmp/clk-gate-zynqmp.c`
- Purpose/integration: implements a ZynqMP gate clock whose enable/disable/state are delegated to firmware with `zynqmp_pm_clock_enable()`, `...disable()`, and `...getstate()`. Registered through `zynqmp_clk_register_gate()`.
- Key points/risks/study notes: important symbols are `struct zynqmp_clk_gate`, `clk_id`, and `zynqmp_clk_gate_ops`. `init.num_parents` is hardcoded to `1` and `gate->flags` is stored but unused in this file, so parent-count/type metadata from the caller is only partially respected.

## `sources/bpf-next/drivers/clk/zynqmp/clk-mux-zynqmp.c`
- Purpose/integration: firmware-backed mux clock with `get_parent`/`set_parent` routed through PM APIs; used as one topology node in the dynamically built clock graph.
- Key points/risks/study notes: `zynqmp_clk_map_mux_ccf_flags()` translates ZynqMP type flags, but the result is only stored in `mux->flags` and never applied to `init.flags`; read-only selection also checks `nodes->type_flag & CLK_MUX_READ_ONLY`, mixing local and CCF flag namespaces. `get_parent()` returns `num_parents` on error as an intentional invalid index sentinel.

## `sources/bpf-next/drivers/clk/zynqmp/clk-zynqmp.h`
- Purpose/integration: shared interface for the ZynqMP clock drivers. It defines the common flag bits, per-type flag bits, `enum topology_type`, `struct clock_topology`, and the registration prototypes each topology node implements.
- Key points/risks/study notes: this header is the contract between firmware-derived topology data in `clkc.c` and node builders in `pll.c`, `divider.c`, `clk-gate-zynqmp.c`, and `clk-mux-zynqmp.c`. Dependencies are the generic clock framework and `linux/firmware/xlnx-zynqmp.h`.

## `sources/bpf-next/drivers/clk/zynqmp/clkc.c`
- Purpose/integration: top-level ZynqMP clock controller. It queries firmware for clock count, attributes, names, topology, parent lists, then registers one `clk_hw` chain per output clock and exposes them via `of_clk_add_hw_provider()`.
- Key points/risks/study notes: key structures are `struct zynqmp_clock`, `clock_parent`, `clock_topology`, and the `clk_topology[]` dispatch table. Risks visible here include fixed-size arrays (`MAX_PARENT`, `MAX_NODES`) with weak bounds checking, `strcat()` on parent names with `MAX_NAME_LEN`, and registration logic that mutates intermediate parent names while constructing chained topology nodes.

## `sources/bpf-next/drivers/clk/zynqmp/divider.c`
- Purpose/integration: adjustable divider clock backed by ZynqMP PM firmware, supporting recalc, rate determination, rate programming, and firmware query of max divisor.
- Key points/risks/study notes: `struct zynqmp_clk_divider` carries `flags`, `is_frac`, `div_type`, and `max_div`; `determine_rate()` uses generic `divider_determine_rate()`. Two visible risks stand out: `zynqmp_clk_map_divider_ccf_flags()` sets `CLK_DIVIDER_HIWORD_MASK` when `ZYNQMP_CLK_DIVIDER_POWER_OF_TWO` is set, which looks like a flag-mapping bug, and the power-of-two path in `set_rate()` can misbehave for `TYPE_DIV2` because `__ffs()` sees the lower halfword sentinel bits first.

## `sources/bpf-next/drivers/clk/zynqmp/pll.c`
- Purpose/integration: ZynqMP PLL node with integer/fractional mode control delegated to firmware; provides `determine_rate`, `recalc_rate`, `set_rate`, and gate-style enable/disable.
- Key points/risks/study notes: important symbols are `PLL_FBDIV_MIN..MAX`, VCO range constants, `PLL_MODE_INT/FRAC`, and the `set_pll_mode` flag that forces a re-enable after fractional-mode changes. The largest visible risk is semantic: `zynqmp_pll_set_rate()` returns the programmed rate on success, but `clk_ops.set_rate` is an `int` status callback, so positive “success” values are suspicious.

## `sources/bpf-next/drivers/clocksource/Kconfig`
- Purpose/integration: master Kconfig menu for generic timer, clockevent, and clocksource drivers. It introduces helper symbols like `TIMER_OF`, `TIMER_ACPI`, `TIMER_PROBE`, then dozens of platform-specific switches.
- Key points/risks/study notes: dependencies fan out across `OF`, `ACPI`, `COMMON_CLK`, architecture symbols, and watchdog/MFD helpers. Within this subset, it is the build-time entry point for the `drivers/clocksource/*` implementations and exposes arch-specific tuning like `ARM_GT_INITIAL_PRESCALER_VAL`.

## `sources/bpf-next/drivers/clocksource/Makefile`
- Purpose/integration: maps the clocksource/timer Kconfig symbols to object files, including common helpers (`timer-of.o`, `timer-probe.o`) and many SoC-specific drivers.
- Key points/risks/study notes: this file is the visible build graph for the clocksource subtree. Reading it alongside `Kconfig` is useful because it shows which helper objects are standalone infrastructure versus end-device drivers.

## `sources/bpf-next/drivers/clocksource/acpi_pm.c`
- Purpose/integration: ACPI PM timer clocksource with chipset workarounds, suspend/resume callback hooks, initialization-time monotonicity/rate verification, and a `pmtmr=` boot override.
- Key points/risks/study notes: core symbols are `pmtmr_ioport`, `acpi_pm_read_verified()`, `clocksource_acpi_pm`, and PCI fixups that lower rating and switch to slow verified reads for buggy chipsets. Visible design tradeoff: only one global suspend/resume callback can be registered at a time.

## `sources/bpf-next/drivers/clocksource/arc_timer.c`
- Purpose/integration: ARC timer support covering 64-bit GFRC/RTC clocksources, 32-bit TIMER1 clocksource, and TIMER0 clockevent. It registers via `TIMER_OF_DECLARE()` and CPU hotplug callbacks.
- Key points/risks/study notes: `arc_get_timer_clk()` provides the shared clock rate; `arc_cs_setup_*()` choose which counter variant is usable based on hardware and SMP status. The visible init sequencing is order-sensitive: `arc_of_timer_init()` uses a static `init_count` to assign the first node to clockevent setup and the next to clocksource setup.

## `sources/bpf-next/drivers/clocksource/arm_arch_timer.c`
- Purpose/integration: the main ARM architected timer driver, covering clocksource registration, per-CPU clockevents, DT/ACPI probing, event stream support, erratum handling, and KVM/PTP integration.
- Key points/risks/study notes: important symbols are `arch_timer_rate`, `arch_timer_ppi[]`, `arch_timer_read_counter`, `clocksource_counter`, `ool_workarounds[]`, and the DT/ACPI init paths. The main study area is control-flow complexity: PPI selection, secure/physical/virtual timer choice, VDSO mode changes, and per-CPU/global erratum handling all interact.

## `sources/bpf-next/drivers/clocksource/arm_arch_timer_mmio.c`
- Purpose/integration: memory-mapped variant of the ARM generic timer, packaged as a platform driver. It picks a usable frame, then registers both a clockevent device and a clocksource.
- Key points/risks/study notes: `struct arch_timer`, `find_best_frame()`, `arch_timer_mmio_set_next_event()`, and `arch_mmio_counter_read()` are the main anchors. The frame-selection logic actively writes `CNTACR` to probe capabilities, so integration depends on firmware exposing sane control frames and IRQs.

## `sources/bpf-next/drivers/clocksource/arm_global_timer.c`
- Purpose/integration: Cortex-A9 global timer driver providing a 64-bit clocksource plus per-CPU clockevent devices, with parent-clock notifier support to survive frequency changes.
- Key points/risks/study notes: key symbols are `gt_compare_set()`, `gt_clocksource`, `gt_clockevent_interrupt()`, the prescaler helpers, and `gt_prescaler_configs[]` which includes `xlnx,zynq-7000`. Risks are mostly around frequency-change coordination: the notifier rejects new rates that cannot be matched by the prescaler mask.

## `sources/bpf-next/drivers/clocksource/armv7m_systick.c`
- Purpose/integration: minimalist SysTick clocksource-only driver. It maps the registers, finds the rate from DT or a parent clock, enables the free-running counter, and registers a 24-bit down-counting MMIO clocksource.
- Key points/risks/study notes: `SYST_RVR`, `SYST_CSR_ENABLE`, and `clocksource_mmio_readl_down` are the important pieces. This file does not provide a clockevent path, so it is only solving timekeeping, not tick delivery.

## `sources/bpf-next/drivers/clocksource/asm9260_timer.c`
- Purpose/integration: Alphascale ASM9260 timer driver using TC0 as a clockevent and TC1 as a clocksource. It relies on the block’s unusual set/clear register aliases.
- Key points/risks/study notes: important symbols are `HW_TCR`, `HW_MCR`, `HW_MR0/HW_MR1`, `event_dev`, and the global `priv`. Study the comment that TC1 needs `MR1 = 0xffffffff` even when match actions are disabled; that is a hardware-specific quirk embedded in the implementation.

## `sources/bpf-next/drivers/clocksource/bcm2835_timer.c`
- Purpose/integration: Broadcom BCM2835 system timer driver. It uses the free-running low counter as clocksource/sched_clock and compare register 3 as a oneshot clockevent.
- Key points/risks/study notes: `system_clock`, `bcm2835_sched_read()`, `bcm2835_time_set_next_event()`, and the per-instance `struct bcm2835_timer` matter most. The design is intentionally simple and CPU0-centric; only one compare channel is consumed and only the 32-bit low counter is exposed to the generic layers.

## `sources/bpf-next/drivers/clocksource/bcm_kona_timer.c`
- Purpose/integration: Broadcom Kona timer driver implementing a oneshot clockevent on top of a free-running 64-bit counter and one compare register.
- Key points/risks/study notes: `kona_timer_get_counter()` does the high/low/high consistency read, `kona_timer_set_next_event()` re-arms compare 0, and `kona_clockevent_timer` is the exported event device. A visible robustness issue is that `request_irq()` failure is only logged; the init path still proceeds and returns success.

## `sources/bpf-next/drivers/clocksource/clksrc-dbx500-prcmu.c`
- Purpose/integration: always-on DBx500 PRCMU timer 4 clocksource. It registers a 32-bit nonstop counter running at the fixed 32.768 kHz rate.
- Key points/risks/study notes: `clksrc_dbx500_prcmu_read()` double-reads the decrementing counter and inverts it to produce an increasing value. Initialization also repairs the timer mode if firmware failed to leave it in continuous mode.

## `sources/bpf-next/drivers/clocksource/clksrc_st_lpc.c`
- Purpose/integration: clocksource driver for the ST low-power controller timer, enabled only when DT property `st,lpc-mode` selects clocksource mode.
- Key points/risks/study notes: `ddata`, `st_clksrc_reset()`, and the 32-bit `LPC_LPT_LSB_OFF` read path are the key symbols. It depends on a parent clock, MMIO mapping, and `dt-bindings/mfd/st-lpc.h`; the visible implementation ignores the MSB register for timekeeping and sched_clock.

## `sources/bpf-next/drivers/clocksource/clps711x-timer.c`
- Purpose/integration: CLPS711X timer driver with two roles selected by DT alias id: one instance becomes the clocksource, another becomes the periodic clockevent.
- Key points/risks/study notes: `clps711x_clksrc_init()` publishes a 16-bit down-counter with sched_clock, `_clps711x_clkevt_init()` programs a prescaler and registers a periodic event source. The visible risk is lifetime management: `clps711x_timer_init()` unmaps `base` unconditionally before return, even though the clocksource path stores it in global `tcd`.

## `sources/bpf-next/drivers/clocksource/dummy_timer.c`
- Purpose/integration: fallback dummy clockevent registered per CPU for architectures that need a broadcast placeholder when no real local event source is available.
- Key points/risks/study notes: the only moving parts are `dummy_timer_evt` and the CPU hotplug registration in `dummy_timer_register()`. It advertises `CLOCK_EVT_FEAT_DUMMY`, so it is intentionally non-functional beyond satisfying framework expectations.

## `sources/bpf-next/drivers/clocksource/dw_apb_timer.c`
- Purpose/integration: reusable core library for Synopsys DesignWare APB timers, exposing helper constructors for a `clock_event_device` and a `clocksource`.
- Key points/risks/study notes: major symbols are `dw_apb_clockevent_init/register()`, `dw_apb_clocksource_init/register()`, `apbt_enable_int()`, and the free-running oneshot emulation in `apbt_set_oneshot()`. This is infrastructure code used by OF glue and potentially board-specific users, so it is the right place to study register semantics.

## `sources/bpf-next/drivers/clocksource/dw_apb_timer_of.c`
- Purpose/integration: OF wrapper for the DesignWare APB timer core. It maps resources, handles resets/clocks, and decides which discovered timer instance becomes clockevent versus clocksource.
- Key points/risks/study notes: `timer_get_base_and_rate()`, `add_clockevent()`, `add_clocksource()`, and `init_sched_clock()` are the key helpers. The `num_called` dispatch is order-dependent: first matching node becomes clockevent, second becomes clocksource, later nodes become extra clockevents.

## `sources/bpf-next/drivers/clocksource/em_sti.c`
- Purpose/integration: Renesas Emma Mobile STI timer driver implemented as a platform driver that shares one hardware block between a 48-bit clocksource and a oneshot clockevent.
- Key points/risks/study notes: `struct em_sti_priv`, `em_sti_start()/stop()` refcount hardware usage between clocksource and clockevent, and `em_sti_set_next()` programs compare A under a raw spinlock. This file is a good study case for shared-hardware arbitration between the two generic timing frameworks.

## `sources/bpf-next/drivers/clocksource/exynos_mct.c`
- Purpose/integration: Samsung Exynos multi-core timer driver. It provides a global free-running clocksource, an optional global comparator clockevent, and local per-CPU clockevents, with DT-driven local-timer IRQ mapping.
- Key points/risks/study notes: important symbols are `exynos4_mct_write()` for posted-write synchronization, `mct_frc`, `mct_comp_device`, `percpu_mct_tick`, and `mct_init_dt()`. The code is highly initialization-sensitive and uses `panic()` on some hardware failures, so timing/IRQ bring-up correctness is assumed rather than gracefully recovered.

## `sources/bpf-next/drivers/clocksource/hyperv_timer.c`
- Purpose/integration: Hyper-V synthetic timer and clocksource driver, with two clocksource backends (`HV_MSR_TIME_REF_COUNT` and TSC reference page) plus per-CPU clockevents using stimer0 in either Direct Mode or legacy VMbus-message mode.
- Key points/risks/study notes: core symbols are `hv_clock_event`, `direct_mode_enabled`, `hv_stimer_alloc()/cleanup()`, `hyperv_cs_tsc`, `hyperv_cs_msr`, and `hv_sched_clock_offset`. The main study topic is the split initialization model: old Hyper-V versions defer timer bring-up until VMbus is ready, while newer versions can register normal per-CPU IRQ-backed clockevents early.

## `sources/bpf-next/drivers/clocksource/i8253.c`
- Purpose/integration: classic PIT support split into a clocksource (`CONFIG_CLKSRC_I8253`) and a clockevent device (`CONFIG_CLKEVT_I8253`), guarded by the exported `i8253_lock`.
- Key points/risks/study notes: `i8253_read()` synthesizes a free-running count from latched PIT count plus `jiffies`; the clockevent side has special disable logic to handle quirky virtual PIT implementations. This file is mostly about hardware and virtualization workarounds, not modern timer design.

## `sources/bpf-next/drivers/clocksource/ingenic-ost.c`
- Purpose/integration: Ingenic OST clocksource platform driver using a TCU-backed operating-system timer and registering both a clocksource and sched_clock.
- Key points/risks/study notes: `struct ingenic_ost_soc_info` selects 32-bit versus 64-bit behavior, `ingenic_ost_probe()` configures the TCU via a parent regmap, and a global `ingenic_ost` pointer backs the read callbacks. A visible bug risk is suspend/resume: PM callbacks call `dev_get_drvdata(dev)`, but this probe path never stores driver data with `platform_set_drvdata()`.
