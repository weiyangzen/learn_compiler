## `sources/bpf-next/include/linux/clk-provider.h`
- Purpose: provider-side Common Clock Framework header. It defines the core provider contract (`struct clk_hw`, `struct clk_ops`, registration APIs, DT provider hooks) plus reusable clock building blocks such as fixed-rate, gate, divider, mux, fixed-factor, fractional divider, multiplier, and composite clocks.
- Important symbols/configuration: top-level `CLK_*` flags influence framework behavior such as parent propagation, gating requirements, critical clocks, and cache bypassing; `struct clk_rate_request` and `clk_hw_*determine_rate*()` encode rate negotiation; `struct clk_init_data` is the static registration descriptor; `CLK_HW_INIT*` and `CLK_FIXED_FACTOR*` macros generate compile-time init data.
- Dependencies: pulls in OF clock headers and relies on opaque framework internals (`struct clk_core`, `struct clk`). Many APIs are conditionally stubbed when `CONFIG_OF` or `CONFIG_COMMON_CLK` is off, so callers must tolerate no-op/error-pointer fallbacks.
- Integration role: this is the main ABI between SoC clock drivers and the generic CCF. Provider drivers embed `struct clk_hw` in hardware-specific structs, fill `clk_ops`, register providers, and optionally expose clocks via device tree using `of_clk_add_provider()` or `CLK_OF_DECLARE`.
- Risks: heavy macro surface and multiple parent-description modes (`parent_names`, `parent_data`, `parent_hws`) make mis-registration easy; lock/sleep rules in `clk_ops` are strict; many flags alter semantics subtly; struct layout is effectively stable provider ABI inside the kernel.
- Study notes: map each basic clock type to the ops it promises; distinguish framework flags from hardware-type flags; note the `devm_` and `_parent_hw/_parent_data` variants because they encode how provider drivers resolve parent topology.

## `sources/bpf-next/include/linux/clk.h`
- Purpose: consumer-side clock API header. It exposes acquisition, prepare/enable, rate/parent control, notifier, bulk, devm, optional-clock, and OF lookup APIs.
- Important symbols/configuration: `PRE_RATE_CHANGE`, `POST_RATE_CHANGE`, `ABORT_RATE_CHANGE` define notifier phases; `struct clk_notifier_data` carries old/new rates; `struct clk_bulk_data` drives bulk operations; helpers like `clk_prepare_enable()`, `clk_disable_unprepare()`, `clk_drop_range()`, and `clk_get_optional()` provide common calling patterns.
- Dependencies: gated heavily by `CONFIG_COMMON_CLK`, `CONFIG_HAVE_CLK_PREPARE`, `CONFIG_HAVE_CLK`, and `CONFIG_OF`. When disabled, many functions become inline no-ops, return `0`, `NULL`, or `-ENOTSUPP`.
- Integration role: this is the public in-kernel consumer contract used by device drivers. It abstracts over whether clocks are implemented by CCF, platform code, or absent on the current configuration.
- Risks: fallback stubs can hide missing clock support at compile time; error/NULL conventions differ between “optional” and mandatory APIs; enable/prepare and rate-exclusivity refcounting must be balanced.
- Study notes: separate acquisition APIs from state-transition APIs; remember `clk_prepare()` may sleep while `clk_enable()` may be atomic; optional/devm/bulk helpers are the main ergonomics layer for driver authors.

## `sources/bpf-next/include/linux/clk/analogbits-wrpll-cln28hpc.h`
- Purpose: configuration interface for the Analog Bits WRPLL CLN28HPC PLL algorithm.
- Important symbols/configuration: `DIVQ_VALUES` sizes the cached output-rate sweep; `struct wrpll_cfg` stores divider fields (`divr`, `divf`, `divq`), mode flags, loop-filter `range`, cached rates, and search-state helpers (`max_r`, `init_r`); flag masks distinguish bypass, reset, and internal/external feedback.
- Dependencies: only depends on `<linux/types.h>`, so the PLL math/configuration logic is intentionally isolated from CCF types.
- Integration role: likely used by a provider driver that computes register programming for a target PLL rate, then writes hardware-specific registers using the filled `wrpll_cfg`.
- Risks: comments note external feedback is not yet supported; field semantics are hardware-facing rather than human-facing (`divr/divf` are actual divisors minus one, `divq` is logarithmic), so off-by-one errors are an obvious hazard.
- Study notes: the header is algorithm-focused, not a full driver API. `wrpll_configure_for_rate()` computes a config; `wrpll_calc_output_rate()` and `wrpll_calc_max_lock_us()` are readback/timeout helpers.

## `sources/bpf-next/include/linux/clk/at91_pmc.h`
- Purpose: register and bitfield definitions for the Atmel/Microchip AT91 PMC block across several SoC generations.
- Important symbols/configuration: large set of offsets (`AT91_PMC_SCER`, `AT91_PMC_MCKR`, `AT91_PMC_PCR`, `AT91_PMC_AUDIO_PLL*`, etc.) and bit macros for PLLs, master clock selection/prescalers, USB, programmable clocks, interrupt/status, write-protect, and newer PMC v2/SAMA7G5 fields.
- Dependencies: only `<linux/bits.h>`. It is a pure MMIO description header for provider/SoC code.
- Integration role: used by AT91 clock drivers to encode register programming without open-coded constants. The mix of old/new generations in one header suggests shared driver code with runtime/compile-time SoC differentiation.
- Risks: many symbols reuse offsets for different chip families; some bits are family-specific despite sharing names; incorrect SoC matching would program wrong registers. This header is register-ABI critical.
- Study notes: treat it as a hardware map, not an algorithm. The comments marking `[some SAM9 only]`, `[SAMA7G5 only]`, etc. are the key to understanding safe usage.

## `sources/bpf-next/include/linux/clk/clk-conf.h`
- Purpose: small helper header for applying device-tree clock defaults.
- Important symbols/configuration: `of_clk_set_defaults(struct device_node *node, bool clk_supplier)` is the only API; stubbed to `0` unless both `CONFIG_OF` and `CONFIG_COMMON_CLK` are enabled.
- Dependencies: depends on DT and CCF presence; otherwise compiles callers away cleanly.
- Integration role: lets DT-aware drivers apply `assigned-clocks`-style default configuration during init/probe without open-coding Kconfig guards.
- Risks: the stubbed success path can make missing functionality easy to overlook in non-DT or non-CCF builds.
- Study notes: this is infrastructure glue, not a provider or consumer API surface.

## `sources/bpf-next/include/linux/clk/davinci.h`
- Purpose: minimal early-init declaration for TI DaVinci clock setup.
- Important symbols/configuration: `da850_pll0_init(struct device *dev, void __iomem *base, struct regmap *cfgchip)`.
- Dependencies: uses `struct device`, MMIO, and `regmap`, implying mixed direct-register and syscon-like access during initialization.
- Integration role: board/SoC startup code can call into the DaVinci PLL driver before normal probe sequencing is fully available.
- Risks: early-boot init APIs usually have ordering assumptions; this header exposes only PLL0 init, so additional clock setup likely lives elsewhere.
- Study notes: the narrow surface suggests this is a handoff entrypoint rather than a general-purpose provider API.

## `sources/bpf-next/include/linux/clk/imx.h`
- Purpose: i.MX-specific clock control hook.
- Important symbols/configuration: `imx6sl_set_wait_clk(bool enter)`.
- Dependencies: only `<linux/types.h>`.
- Integration role: likely toggles wait-mode clock behavior on i.MX6SL power-management paths.
- Risks: the semantic surface is tiny and platform-specific; misuse outside matching low-power transitions could affect suspend/idle behavior.
- Study notes: this is not a CCF abstraction, just a platform hook exported from clock code.

## `sources/bpf-next/include/linux/clk/mxs.h`
- Purpose: MXS/Freescale SoC-specific clock mux hook.
- Important symbols/configuration: `mxs_saif_clkmux_select(unsigned int clkmux)`.
- Dependencies: none beyond the declaration itself.
- Integration role: lets non-clock code request SAIF clock-mux changes without manipulating clock-provider internals directly.
- Risks: no enum/type safety for `clkmux`; valid values must be known from the implementation or hardware docs.
- Study notes: narrow platform helper, not general clock framework API.

## `sources/bpf-next/include/linux/clk/pxa.h`
- Purpose: PXA-family clock initialization and a few PXA3xx runtime helpers.
- Important symbols/configuration: init entrypoints `pxa25x_clocks_init()`, `pxa27x_clocks_init()`, `pxa3xx_clocks_init()`; optional `pxa3xx_get_clk_frequency_khz()` and `pxa3xx_clk_update_accr()` gated by `CONFIG_PXA3xx`.
- Dependencies: MMIO init registers and `CONFIG_PXA3xx` feature gating.
- Integration role: platform bring-up code initializes SoC clock trees; PXA3xx-specific call sites can query/update ACCR when enabled.
- Risks: when `CONFIG_PXA3xx` is off, helpers silently become zero/no-op macros, which changes behavior rather than failing loudly.
- Study notes: this is legacy platform clock glue rather than modern per-device CCF consumer code.

## `sources/bpf-next/include/linux/clk/renesas.h`
- Purpose: Renesas clock-domain integration header plus PLL-parameter helpers for newer RZ families.
- Important symbols/configuration: CPG/MSTP and MSSR attach/detach hooks for genpd; `rzg2l_cpg_dsi_div_set_divider()` gated by `CONFIG_CLK_RZG2L`; `struct rzv2h_pll_limits`, `struct rzv2h_pll_pars`, `struct rzv2h_pll_div_pars`, and `RZV2H_CPG_PLL_DSI_LIMITS()` macro encode PLL search constraints/results.
- Dependencies: includes `clk-provider.h`, units helpers (`MEGA`), PM-domain forward declarations, and Kconfig-gated stubs.
- Integration role: bridges Renesas clock drivers with power domains and supplies reusable math/config descriptions for RZV2H PLL programming.
- Risks: attach/detach APIs degrade to `NULL` macros for some configs, so callers likely pass function pointers conditionally; PLL fields are in mixed units and signedness (`k` as signed DSM term), so interpretation matters.
- Study notes: there are two layers here: legacy domain-attach hooks and newer PLL solver API. Keep them separate when tracing usage.

## `sources/bpf-next/include/linux/clk/samsung.h`
- Purpose: Samsung S3C64XX common-clock init hook.
- Important symbols/configuration: `s3c64xx_clk_init(struct device_node *np, unsigned long xtal_f, unsigned long xusbxti_f, bool s3c6400, void __iomem *base)`, stubbed away unless `CONFIG_S3C64XX_COMMON_CLK`.
- Dependencies: DT node, MMIO base, and a SoC-variant boolean.
- Integration role: platform init code supplies crystal frequencies and register base to bootstrap the Samsung clock provider.
- Risks: stubbed no-op on disabled config; two external frequency inputs imply board data/DT correctness is critical.
- Study notes: legacy-style SoC init entrypoint, not generic CCF consumer API.

## `sources/bpf-next/include/linux/clk/spear.h`
- Purpose: ST SPEAr family clock init declarations.
- Important symbols/configuration: `spear3xx_clk_init()`, `spear6xx_clk_init()`, `spear1310_clk_init()`, `spear1340_clk_init()`, each `__init` where applicable and Kconfig-gated per family.
- Dependencies: SoC-family Kconfig symbols and MMIO bases.
- Integration role: early platform code calls the relevant init helper for the active SPEAr SoC.
- Risks: disabled configs silently compile to empty inline functions; signatures differ by SoC, so generic call sites must already know the exact family.
- Study notes: this header is purely platform bootstrap plumbing.

## `sources/bpf-next/include/linux/clk/sunxi-ng.h`
- Purpose: Allwinner sunxi-ng clock helper declarations.
- Important symbols/configuration: `sunxi_ccu_set_mmc_timing_mode()`, `sunxi_ccu_get_mmc_timing_mode()`, and `sun6i_rtc_ccu_probe()`.
- Dependencies: uses `struct clk`, `struct device`, and MMIO.
- Integration role: exposes a small control surface for MMC timing-mode selection and RTC CCU probing outside the immediate driver implementation.
- Risks: timing-mode APIs take raw `struct clk *`, so misuse depends on caller knowing the clock is MMC-capable.
- Study notes: this is targeted integration glue around the broader sunxi CCU implementation.

## `sources/bpf-next/include/linux/clk/tegra.h`
- Purpose: Tegra-specific clock/reset coordination API, especially for CPU CAR control and EMC timing interaction.
- Important symbols/configuration: `struct tegra_cpu_car_ops` abstracts reset/gate/suspend operations; inline wrappers like `tegra_wait_cpu_in_reset()` and `tegra_enable_cpu_clock()` enforce presence with `WARN_ON`; EMC hooks define callback typedefs, config structs, and SoC-specific attach/start/control APIs for Tegra20/124/210.
- Dependencies: Kconfig-heavy; behavior changes across `CONFIG_ARCH_TEGRA`, per-SoC configs, and `CONFIG_PM_SLEEP`.
- Integration role: provides a stable cross-subsystem handoff between CPU hotplug/PM/memory-controller code and Tegra clock drivers.
- Risks: global pointer `tegra_cpu_car_ops` must be initialized before use; many wrappers only warn and return on missing ops, which can degrade functionality silently after boot-time warning spam.
- Study notes: the header combines three concerns: CPU reset/gating, EMC timing-change callbacks, and Tegra210 PLL/EMC special cases. Trace them separately.

## `sources/bpf-next/include/linux/clk/ti.h`
- Purpose: TI/OMAP clock-provider internals header for DPLLs, `clk_hw_omap`, low-level register ops, DT/provider setup, and feature flags.
- Important symbols/configuration: `struct clk_omap_reg` abstracts register location; `struct dpll_data` stores a large DPLL programming model including cached rounded values, masks, SSC controls, and operational limits; `struct clk_hw_omap` wraps provider state; `struct ti_clk_ll_ops` virtualizes register access and clockdomain callbacks; feature flags in `struct ti_clk_features` describe SoC quirks.
- Dependencies: includes `clk-provider.h` and `clkdev.h`; relies on opaque `struct clockdomain`, `regmap`, and DT node types.
- Integration role: this is the main internal contract for TI clock drivers, separating SoC-specific tables, low-level MMIO/regmap accessors, and generic DPLL/clock behavior.
- Risks: many cached fields inside `struct dpll_data` are mutable shared state; comments acknowledge design debt around read-only vs runtime data. Incorrect low-level ops setup would corrupt all clock access. Flags and masks are dense and hardware-specific.
- Study notes: understand the layering: provider objects (`clk_hw_omap`), DPLL-specific math/state (`dpll_data`), and platform glue (`ti_clk_ll_ops`, DT init helpers). This header is central for TI clock driver archaeology.

## `sources/bpf-next/include/linux/clk/zynq.h`
- Purpose: Zynq-specific clock init and PLL registration declarations.
- Important symbols/configuration: `zynq_clock_init()` and `clk_register_zynq_pll(...)`.
- Dependencies: uses MMIO register pointers and a caller-supplied `spinlock_t`.
- Integration role: platform code initializes the Zynq clock subsystem, while provider code can instantiate a Zynq PLL with explicit control/status register pointers and lock-bit index.
- Risks: raw register-pointer API means the caller owns all address mapping and locking correctness.
- Study notes: narrow provider-facing API; unlike generic CCF helpers, this is hardware-specific and probably predates broader helper consolidation.

## `sources/bpf-next/include/linux/clkdev.h`
- Purpose: clock lookup/alias infrastructure for mapping `(dev_id, con_id)` pairs to `struct clk` or `struct clk_hw`.
- Important symbols/configuration: `struct clk_lookup` stores lookup entries; `CLKDEV_INIT` is a static initializer; `clkdev_add/drop/create`, `clk_register_clkdev()`, and alias helpers build the lookup table.
- Dependencies: includes slab for dynamic entry allocation and depends on both consumer (`struct clk`) and provider (`struct clk_hw`) types.
- Integration role: legacy and platform code can register named clock mappings independently of DT phandles, enabling `clk_get()` resolution by device name/connection ID.
- Risks: lookup namespace is string-based and global, so collisions or stale aliases are plausible. Both `clk` and `clk_hw` fields exist in one struct, so users must populate the right side consistently.
- Study notes: this is the non-DT discovery layer for the clock framework.

## `sources/bpf-next/include/linux/clockchips.h`
- Purpose: generic clockevents framework header for event/tick devices.
- Important symbols/configuration: `enum clock_event_state` models lifecycle; `CLOCK_EVT_FEAT_*` bits describe capabilities and x86-specific quirks; `struct clock_event_device` defines programming callbacks, timing conversion fields, state transitions, affinity/broadcast metadata, and suspend/resume hooks; helpers like `clockevent_state_*()` and `div_sc()` support common logic.
- Dependencies: available only under `CONFIG_GENERIC_CLOCKEVENTS`, pulling in clocksource, cpumask, ktime, notifier, and optional broadcast/tick-oneshot interfaces.
- Integration role: timer interrupt providers register a `clock_event_device`; the core selects, configures, and drives them for periodic or oneshot tick delivery.
- Risks: callback contract is rich and timing-sensitive; incorrect `mult/shift` or delta bounds corrupt scheduler timekeeping. Feature flags affect core behavior materially, especially broadcast and coupled-clocksource modes.
- Study notes: distinguish clockevents from clocksources: this header is about “when to interrupt next,” not free-running time measurement.

## `sources/bpf-next/include/linux/clocksource.h`
- Purpose: generic clocksource framework header for free-running time counters and associated registration/conversion helpers.
- Important symbols/configuration: `struct clocksource` holds `read`, mask, mult/shift, rating, flags, suspend/resume hooks, watchdog state, and `vdso_clock_mode`; flag bits include continuity, watchdog eligibility, high-res validity, instability, suspend-nonstop, and coupled-event support; helpers convert frequency to multipliers and cycles to nanoseconds.
- Dependencies: broad timekeeping stack, OF, arch div/io helpers, VDSO clocksource definitions, and optional arch clocksource init.
- Integration role: hardware counter drivers register clocksources; timekeeping selects the best rated stable source; watchdog logic monitors drift/instability.
- Risks: timing math is central kernel ABI behavior; wrong mask/mult/shift or `read()` semantics can poison all timekeeping. Flags such as `CLOCK_SOURCE_CAN_INLINE_READ` and `CLOCK_SOURCE_HAS_COUPLED_CLOCK_EVENT` drive hot-path assumptions.
- Study notes: the comments explicitly describe rating bands and hot-path design assumptions. `struct clocksource_base` is a newer relationship model for derived clocksources and snapshot validation.

## `sources/bpf-next/include/linux/clocksource_ids.h`
- Purpose: enumerates stable clocksource identifiers.
- Important symbols/configuration: `enum clocksource_ids` includes generic, ARM arch counter, s390 TOD, x86 TSC variants, KVM clock, ART, and `CSID_MAX`.
- Dependencies: consumed by clocksource/clockevent code and snapshot/validation logic.
- Integration role: gives clocksources an identity beyond pointer equality, especially for cross-subsystem snapshots and coupled relationships.
- Risks: enum expansion is ABI-like inside the kernel; callers may rely on specific IDs being unique and stable.
- Study notes: tiny header, but it underpins `clocksource.id` and `clock_event_device.cs_id`.

## `sources/bpf-next/include/linux/closure.h`
- Purpose: asynchronous reference-counted “closure” framework used to coordinate multi-step async work and parent/child completion chaining.
- Important symbols/configuration: `struct closure` combines embedded work item state, parent pointer, atomic remaining count, debug metadata, and optional continuation function; `closure_get()/put()`, `closure_sync()`, `continue_at()`, `closure_return()`, and `closure_call()` are the core control-flow primitives; `struct closure_waitlist` plus `closure_wait_event*` macros support event-driven waiting.
- Dependencies: workqueues, llist, scheduler headers, atomics, and optional `CONFIG_DEBUG_CLOSURES`.
- Integration role: provides a kernel-internal async orchestration pattern that mixes synchronous waiting and deferred continuation while preserving ownership/refcount rules.
- Risks: this API is subtle. The comments explicitly warn that `continue_at()` must be followed by immediate return; reference ownership changes across continuations; the state bits piggyback on the refcount word; misuse can cause races or use-after-free.
- Study notes: the extensive header comment is essential reading. The model is closer to a stackless async state machine than a conventional closure in language-runtime terms.

## `sources/bpf-next/include/linux/cma.h`
- Purpose: Contiguous Memory Allocator API.
- Important symbols/configuration: `struct cma` is opaque; exported queries expose base/size/name; reservation APIs declare or initialize CMA areas; allocation APIs (`cma_alloc`, `cma_release`, frozen variants) manage contiguous page ranges; constants describe minimum alignment and area naming.
- Dependencies: NUMA, init-time reservation, and page allocator concepts such as pageblocks.
- Integration role: subsystems needing large physically contiguous memory carve out named CMA regions and allocate/release from them later.
- Risks: CMA is tightly coupled to boot-time memory layout and migration behavior; reservation failures or wrong alignment/order parameters can break later allocations. The API mixes init-only and runtime functions.
- Study notes: `cma_declare_contiguous_nid()` is the central reservation primitive; frozen allocation variants suggest special handling for page state/migration paths.

## `sources/bpf-next/include/linux/cmpxchg-emu.h`
- Purpose: declaration for emulated small-width compare-and-exchange on architectures lacking native byte/halfword cmpxchg.
- Important symbols/configuration: `cmpxchg_emu_u8(volatile u8 *p, uintptr_t old, uintptr_t new)`.
- Dependencies: relies on `u8` and `uintptr_t`; the comment says the implementation is built on 4-byte cmpxchg.
- Integration role: architecture-independent code can call a uniform helper when sub-word atomic compare-exchange must be synthesized.
- Risks: only the `u8` entrypoint is declared here despite the comment mentioning 1-byte and 2-byte operations; that mismatch is worth checking in implementation/users.
- Study notes: because this is an atomic primitive, memory-ordering semantics live in the implementation, not visible here.

## `sources/bpf-next/include/linux/cn_proc.h`
- Purpose: process-events connector API between task lifecycle hooks and the connector subsystem.
- Important symbols/configuration: exported hooks for fork, exec, id change, session id, ptrace, comm change, coredump, and exit; all stub to empty inline functions when `CONFIG_PROC_EVENTS` is disabled.
- Dependencies: imports UAPI event definitions from `<uapi/linux/cn_proc.h>` and assumes `struct task_struct`.
- Integration role: kernel task-management code can emit connector notifications without surrounding each call with Kconfig checks.
- Risks: disabled-config stubs silently drop all events; no return codes means producers cannot observe delivery issues.
- Study notes: this is a classic internal-notification fanout header: minimal API, all semantics defined by event consumers and the connector implementation.

## `sources/bpf-next/include/linux/cnt32_to_63.h`
- Purpose: macro-based algorithm for extending a frequently sampled 32-bit monotonically increasing hardware counter to a lock-free 63-bit software value.
- Important symbols/configuration: `union cnt32_to_63` shapes endian-correct hi/lo access; `cnt32_to_63(cnt_lo)` maintains a static high word synchronized using the top bit of the sampled low word, with `smp_rmb()` and wrap detection.
- Dependencies: compiler/types/byteorder plus atomicity assumptions about word-sized stores.
- Integration role: intended for sched-clock/timecounter-like code that needs a non-wrapping monotonic value from a short hardware counter without locks.
- Risks: the header comment lists strict correctness requirements: must be called at least every half period, must not be delayed too long, and must read the live counter expression directly rather than a cached variable. Violating these breaks monotonicity.
- Study notes: this is one of the rare macro APIs where the comment is part of the contract. The returned top bit is garbage unless later arithmetic naturally discards it.

## `sources/bpf-next/include/linux/cnum.h`
- Purpose: circular-number range abstraction for 32-bit and 64-bit integer domains, representing signed and unsigned ranges uniformly on a wraparound ring.
- Important symbols/configuration: `struct cnum32`/`cnum64` store `base` and `size` of a clockwise arc; macros define unbounded and empty ranges; APIs construct from signed/unsigned ranges, query min/max, intersect, test membership/const/empty/subset, add, negate, and convert 64-bit to 32-bit forms.
- Dependencies: only `<linux/types.h>`.
- Integration role: gives kernel code a compact way to reason about wraparound integer constraints without splitting logic into signed and unsigned special cases.
- Risks: semantics are non-obvious: `size` excludes `base`, and full-range representation is encoded specially to avoid overflow. Callers that assume linear intervals will mis-handle wraparound cases.
- Study notes: the header comment is the main conceptual guide. This looks like a recent generic math utility and may be used in verifier/range-analysis style code.

## `sources/bpf-next/include/linux/coda.h`
- Purpose: thin kernel wrapper around the UAPI Coda filesystem header plus legacy licensing text.
- Important symbols/configuration: defines `u_quad_t` locally, then includes `<uapi/linux/coda.h>`.
- Dependencies: primarily the UAPI header; no kernel-private APIs are declared here.
- Integration role: provides in-kernel code a conventional include path for Coda types/constants while preserving historic definitions.
- Risks: local typedef of `u_quad_t` is legacy baggage and could clash conceptually with modern type conventions, though the include guard confines it.
- Study notes: almost all substantive protocol/layout definitions are in the UAPI file, not visible here.

## `sources/bpf-next/include/linux/codetag.h`
- Purpose: generic code-tagging framework for creating and iterating tagged callsites stored in dedicated ELF sections.
- Important symbols/configuration: `struct codetag` records module name, function, filename, line, and flags; `struct codetag_type_desc` describes a tag section and module load/unload hooks; `CODE_TAG_INIT` populates metadata at compile time; iterator and module-section helpers support runtime discovery and module integration.
- Dependencies: types plus optional module support; section naming is based on `__start_`/`__stop_` ELF linker symbols.
- Integration role: subsystems can define a codetag type, emit tagged records into custom ELF sections, then iterate/report them at runtime, including across modules.
- Risks: section-memory management for modules is conditional and customizable; incorrect `tag_size` or section handling would corrupt iteration. This is tightly coupled to linker/module loader behavior.
- Study notes: useful to view as metadata instrumentation infrastructure rather than tracing proper. `CODETAG_FLAG_INACCURATE` hints some tags may be approximate.

## `sources/bpf-next/include/linux/comedi/comedi_8254.h`
- Purpose: generic COMEDI support for 8254 timer/counter chips.
- Important symbols/configuration: oscillator-base constants, register map/control-word macros, `struct comedi_8254` state (I/O callback, access width, divisors, source selection, busy flags, optional `insn_config` hook), and helper APIs for mode/load/read/write, pacer control, divisor calculation, and subdevice init/allocation.
- Dependencies: COMEDI core types plus optional `CONFIG_HAS_IOPORT` for port-mapped allocation.
- Integration role: lets low-level COMEDI drivers reuse common 8254 logic regardless of whether access is IO-port, MMIO, or callback-based.
- Risks: counter semantics are hardware-specific, including zero mapping to `0x10000`; pacing uses cascaded divisors and mutable cached state, so races or stale divisor programming are possible if not serialized.
- Study notes: `iocb` abstraction is the main portability point. This header mixes raw register constants with higher-level pacer helpers.

## `sources/bpf-next/include/linux/comedi/comedi_8255.h`
- Purpose: generic COMEDI support for 8255 digital I/O subdevices.
- Important symbols/configuration: register offsets/control bits and init helpers for I/O-port, MMIO, or callback-backed access; `subdev_8255_regbase()` exposes configured base.
- Dependencies: COMEDI core and optional `CONFIG_HAS_IOPORT`.
- Integration role: low-level drivers can instantiate a standard 8255-backed COMEDI subdevice without rewriting common DIO control logic.
- Risks: port direction/mode encoding lives in control-word bits and must match hardware wiring; `CONFIG_HAS_IOPORT` absence turns port-IO init into `-ENXIO`.
- Study notes: smaller and simpler than the 8254 helper; mostly a subdevice-construction convenience layer.

## `sources/bpf-next/include/linux/comedi/comedi_isadma.h`
- Purpose: COMEDI helper API for ISA DMA setup and buffer management.
- Important symbols/configuration: `COMEDI_ISADMA_READ/WRITE` abstract DMA modes; `struct comedi_isadma_desc` describes one DMA buffer; `struct comedi_isadma` aggregates descriptors, channels, and device pointer; APIs program/disable/poll DMA, set mode, and allocate/free descriptor sets.
- Dependencies: gated by `CONFIG_ISA_DMA_API`; otherwise all helpers degrade to inert stubs/NULL.
- Integration role: COMEDI ISA drivers can share DMA buffer allocation and controller programming logic rather than open-coding ISA DMA handling.
- Risks: ISA DMA is fragile and highly hardware-dependent; the stubbed disabled-config behavior can hide absent DMA support. Dual-channel support (`chan`/`chan2`) implies some drivers depend on paired DMA flows.
- Study notes: this is transport plumbing for old bus hardware, not COMEDI data-path logic itself.

## `sources/bpf-next/include/linux/comedi/comedi_pci.h`
- Purpose: PCI bus glue for COMEDI drivers.
- Important symbols/configuration: vendor IDs not in generic PCI headers, device conversion helper, enable/disable/detach helpers, auto-config entrypoints, driver register/unregister helpers, and `module_comedi_pci_driver()` boilerplate macro.
- Dependencies: PCI core plus COMEDI core.
- Integration role: standardizes how a PCI driver binds a COMEDI low-level driver to PCI probe/remove and resource management.
- Risks: `comedi_pci_enable()` and auto-config paths imply ownership transfer between PCI and COMEDI layers; misordered teardown could leak or double-release resources.
- Study notes: compare with the PCMCIA/USB headers: they all provide similar bus-adapter patterns around COMEDI core registration.

## `sources/bpf-next/include/linux/comedi/comedi_pcmcia.h`
- Purpose: PCMCIA bus glue for COMEDI drivers.
- Important symbols/configuration: conversion helper, enable/disable with a caller-supplied configuration-check callback, auto-config/unconfig, register/unregister helpers, and `module_comedi_pcmcia_driver()`.
- Dependencies: PCMCIA CIS/device-service headers plus COMEDI core.
- Integration role: adapts COMEDI low-level drivers to PCMCIA probe/configuration and removal flows.
- Risks: configuration is partly callback-driven (`conf_check`), so correctness depends on low-level driver filtering card resources properly.
- Study notes: same overall pattern as the PCI/USB wrappers, but with more card-configuration involvement.

## `sources/bpf-next/include/linux/comedi/comedi_usb.h`
- Purpose: USB bus glue for COMEDI drivers.
- Important symbols/configuration: interface/device conversion helpers, auto-config/unconfig, register/unregister helpers, and `module_comedi_usb_driver()`.
- Dependencies: USB core plus COMEDI core.
- Integration role: lets a USB driver hand off probe/remove lifetime to COMEDI core while keeping USB transport specifics in the low-level driver.
- Risks: lifetime coupling between `usb_interface`, `usb_device`, and COMEDI buffers/subdevices is not visible here but is central to safe detach handling.
- Study notes: the simplest of the COMEDI bus wrappers because USB resource setup is mostly handled by the USB core itself.

## `sources/bpf-next/include/linux/comedi/comedidev.h`
- Purpose: primary kernel-internal COMEDI core header. It defines the main device, subdevice, async-buffer, and driver structs, plus a large set of helpers for commands, ranges, buffering, firmware loading, resource requests, and registration.
- Important symbols/configuration: `struct comedi_subdevice` is the key per-function-unit object with instruction handlers, async command hooks, buffer/DMA config, range/maxdata metadata, and readback state; `struct comedi_async` models the ring-buffer pipeline with write/munge/read counts and callbacks; `struct comedi_driver` defines attach/detach/auto_attach and board-name matching; `struct comedi_device` aggregates lifetime, hardware resources, subdevices, default read/write subdevices, and driver hooks.
- Dependencies: broad kernel infrastructure including DMA mapping, locking, completions, kref, and COMEDI UAPI types. Several helpers also interoperate with `comedi_8254`.
- Integration role: every kernel COMEDI driver is built around these structs and helper APIs. This header is effectively the internal COMEDI subsystem ABI.
- Risks: the async-buffer invariants are subtle and carefully documented; handlers may be called in many states, including detach/error cleanup. Many fields are partly initialized by core and partly by drivers, so ownership boundaries matter. A large amount of behavior is encoded through function pointers and flags.
- Study notes: the long comments are essential. Focus first on the lifecycle of `comedi_device`/`comedi_subdevice`, then on `comedi_async` count semantics, then on helper families such as trigger validation, buffer management, and resource allocation.
