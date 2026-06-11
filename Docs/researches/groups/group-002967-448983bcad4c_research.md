## `sources/bpf-next/drivers/peci/controller/peci-npcm.c`
Purpose: platform PECI host-controller driver for Nuvoton NPCM SoCs; it translates `peci_controller_ops.xfer` calls into MMIO register programming plus IRQ/completion-based command completion.

Important symbols/configuration: `struct npcm_peci` holds regmap/clk/irq/completion/spinlock state; `npcm_peci_xfer()` polls `NPCM_PECI_CTRL_START_BUSY`, writes address/length/command/data, starts transfer, waits up to `cmd_timeout_ms`; `npcm_peci_irq_handler()` accumulates `DONE/CRC/ABRT` bits into `priv->status` and completes the transfer; defaults are `NPCM_PECI_CMD_TIMEOUT_MS_DEFAULT=1000`, host-negotiated bit rate `15`, pull-down `0`. Device matching is via `nuvoton,npcm750-peci` and `nuvoton,npcm845-peci`.

Dependencies: Linux regmap, platform IRQ/MMIO helpers, clock framework, completions/spinlocks, and the PECI core `devm_peci_controller_add()` API.

Integration role: this is the hardware backend under the generic PECI bus; after probe it registers one PECI controller device, which the core then scans for PECI targets.

Risks: TX/RX buffer lengths are only masked to 7 bits here and rely on higher layers for bounds; IRQ handler ORs status across interrupts, so stale status handling depends on `priv->status = 0` before start; timeout/error paths do not attempt controller reset. Note the `NPCM_INTCR3_*` definitions are present but unused in this file.

Study notes: follow the transfer lifecycle across `npcm_peci_xfer()`, the IRQ handler, and `request.c` retry logic; the driver treats only pure `DONE` as success and converts any other accumulated status to `-EIO`.

## `sources/bpf-next/drivers/peci/core.c`
Purpose: PECI bus core for controller registration, bus matching, device probing/removal, and controller lifetime management.

Important symbols/configuration: `peci_controller_alloc()` allocates a controller, requires `ops->xfer`, assigns an ID via `ida_alloc_max(..., U8_MAX, ...)`, initializes `controller->dev`, and `bus_lock`; `devm_peci_controller_add()` sets device name `peci-%d`, enables runtime PM, copies firmware node, registers the device, and schedules `unregister_controller()` cleanup; `peci_controller_scan_devices()` probes the fixed PECI CPU address range.

Dependencies: generic Linux device model, bus infrastructure, IDA, runtime PM, firmware node/property support; internal PECI helpers from `internal.h`.

Integration role: this is the hub between controller drivers and PECI function drivers. It owns `peci_bus_type`, matches `peci_driver.id_table` entries against `peci_device.info.x86_vfm`, and invokes driver `probe/remove`.

Risks: controller scan failures are intentionally ignored in `devm_peci_controller_add()`, so controller registration can succeed with no children and little visibility beyond logs; bus matching assumes a non-NULL `id_table`.

Study notes: the key abstraction boundary is controller-level `.xfer` versus device-level typed drivers; controller registration triggers bus enumeration immediately.

## `sources/bpf-next/drivers/peci/cpu.c`
Purpose: common PECI CPU helper/aggregation driver. It exports reusable read helpers and registers auxiliary devices for CPU-related subfunctions.

Important symbols/configuration: exported helpers `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, `peci_ep_pci_local_read()`, and `peci_mmio_read()` all wrap request constructors from `request.c`, check `peci_request_status()` where applicable, read decoded data, and free the request. `peci_cpu_probe()` stores `struct peci_cpu` and registers auxiliary devices named `cputemp.<id>` and `dimmtemp.<id>`, where `<id>` comes from `peci_device_id.data` such as `hsx`, `icx`, `spr`, `emr`.

Dependencies: PECI core/device types, request helpers, Linux auxiliary bus, and the `peci_device_id` matching table.

Integration role: binds to detected PECI CPU devices by x86 vendor-family-model and fans out higher-level services through auxiliary devices for specialized consumers.

Risks: auxiliary-device creation failures are downgraded to warnings, so partial functionality is expected; helper APIs expose only read paths shown here, not writes.

Study notes: this file is thin by design. The real protocol construction lives in `request.c`; this layer mainly provides stable exported symbols and topology for subdrivers.

## `sources/bpf-next/drivers/peci/device.c`
Purpose: PECI target-device discovery, identification, creation/destruction, and PECI driver registration support.

Important symbols/configuration: `peci_device_create()` validates target address, avoids duplicates, performs a zero-length Ping via `peci_detect()`, allocates a `peci_device`, initializes its bus/device type, populates `device->info` through `peci_device_info_init()`, names it `<controller-id>-<addr>`, and calls `device_add()`. `peci_get_cpu_id()` reads package config `PECI_PCS_PKG_ID / PECI_PKG_ID_CPU_ID`; `peci_get_revision()` fetches DIB and rejects `dib == 0`; `peci_x86_cpu_family/model()` build the x86 VFM used for driver matching.

Dependencies: PECI request helpers, CPU-related constants from `<linux/peci-cpu.h>`, Linux device core, and `peci_bus_type`.

Integration role: bridges raw controller reachability to typed `peci_device` objects that bind against PECI drivers like `peci-cpu`.

Risks: device detection treats `-EIO` and `-ETIMEDOUT` as “not present for now” and suppresses them, which avoids noisy failures but can hide transient/controller issues; delete uses a global mutex plus `device->deleted` flag to avoid double-unregister races.

Study notes: the address space is fixed (`0x30`-`0x37`), and logical socket ID is derived directly as `addr - PECI_BASE_ADDR`.

## `sources/bpf-next/drivers/peci/internal.h`
Purpose: private PECI core header defining internal APIs, constants, and the internal `peci_driver`/`peci_device_id` contracts.

Important symbols/configuration: fixed PECI CPU address range `PECI_BASE_ADDR=0x30`, `PECI_DEVICE_NUM_MAX=8`; request allocation/data-access/xfer helper declarations; `struct peci_device_id { const void *data; u32 x86_vfm; }`; `struct peci_driver` with `probe/remove/id_table`; convenience macros `peci_driver_register()` and `module_peci_driver()`.

Dependencies: Linux device/types headers and public PECI types from other headers included by C files.

Integration role: central internal ABI between `core.c`, `device.c`, `request.c`, controller drivers, and PECI function drivers.

Risks: this is not a stable external interface; exported function declarations and structure layout changes would ripple across the whole PECI subsystem.

Study notes: understand this file before reading the rest; it reveals the subsystem layering and the internal-only helpers each compilation unit relies on.

## `sources/bpf-next/drivers/peci/request.c`
Purpose: request construction/execution/decoding layer for common PECI commands and completion-code handling.

Important symbols/configuration: command constants for GetDIB/GetTemp/pkg-config/PCI/endpoint/MMIO; `peci_request_status()` maps device completion codes to Linux errors (`SUCCESS -> 0`, retry/resource codes -> `-EAGAIN`, invalid -> `-EINVAL`, many hardware faults -> `-EIO`); `peci_request_xfer_retry()` retries non-ping requests for up to `700ms` with exponential backoff and sets `PECI_RETRY_BIT` in `tx.buf[1]` on retries; exported helpers build typed requests and decode little-endian payloads via `get_unaligned_le*()`.

Dependencies: public PECI request structure from `<linux/peci.h>`, PCI address helpers/macros, unaligned access helpers, and controller `.xfer` through `peci_request_xfer()`.

Integration role: this is the protocol library used by device/core drivers and higher-level CPU helpers. It hides wire-format details and retry semantics from callers.

Risks: `peci_request_alloc()` returns `NULL` rather than `ERR_PTR`, so callers must handle that convention correctly; retry logic assumes command byte at `tx.buf[0]` and retry flag at `tx.buf[1]`, making it unsuitable for ping and format-sensitive commands outside this scheme; no DMA support yet.

Study notes: the macro-generated families (`__read_pkg_config`, `__read_pci_config_local`, `__read_ep_pci_config`, `__read_ep_mmio`) are the main API surface; trace one of them into the shared builders to understand the message layouts.

## `sources/bpf-next/drivers/peci/sysfs.c`
Purpose: sysfs glue for PECI bus/device management.

Important symbols/configuration: bus attribute `rescan` accepts a boolean and re-runs `peci_controller_scan_devices()` on every controller attached to `peci_bus_type`; device attribute `remove` accepts a boolean and self-removes the sysfs file before calling `peci_device_destroy()`.

Dependencies: PECI bus/controller/device types and standard sysfs helpers.

Integration role: operational interface for userspace-triggered rescans and device removal.

Risks: rescans are global across the whole PECI bus, not per-controller; the interface is intentionally minimal and trusts userspace boolean writes rather than richer policy.

Study notes: this file pairs with `core.c` and `device.c` to expose discovery/removal lifecycle externally.

## `sources/bpf-next/drivers/perf/Kconfig`
Purpose: top-level perf-driver build configuration menu.

Important symbols/configuration: defines many `config` entries for architecture/vendor PMUs and uncore devices, including `ALIBABA_UNCORE_DRW_PMU`, `APPLE_M1_CPU_PMU`, `ARM_CCI_PMU`, `ARM_CCN`, `CXL_PMU`, `MESON_DDR_PMU`, and their dependency/select structure. It also includes subordinate menus via `source "drivers/perf/hisilicon/Kconfig"`, `arm_cspmu/Kconfig`, and `amlogic/Kconfig`.

Dependencies: Kconfig symbols from core kernel subsystems such as `PERF_EVENTS`, `ARM64`, `ACPI`, `PCI`, `CXL_BUS`, `RISCV_PMU`, etc.

Integration role: enables or disables the compilation units listed in `drivers/perf/Makefile`, and encodes platform constraints plus user-facing help text.

Risks: several entries use `COMPILE_TEST`, so code may build outside its native platform; indentation is inconsistent in a few help blocks but semantics are clear.

Study notes: for this subset, the relevant switches are `ALIBABA_UNCORE_DRW_PMU`, `MESON_DDR_PMU`, `APPLE_M1_CPU_PMU`, `ARM_CCI_PMU` with suboptions, and `ARM_CCN`.

## `sources/bpf-next/drivers/perf/Makefile`
Purpose: maps Kconfig selections to object files/subdirectories.

Important symbols/configuration: `obj-$(CONFIG_...) += ...` entries show build products; relevant subset entries are `alibaba_uncore_drw_pmu.o`, `apple_m1_cpu_pmu.o`, `arm-cci.o`, `arm-ccn.o`, `amlogic/`, and many other PMU drivers. `CONFIG_MESON_DDR_PMU` delegates to the `amlogic` subdirectory.

Dependencies: Kbuild and the symbols defined in `drivers/perf/Kconfig` and child Kconfigs.

Integration role: final compile/link wiring for perf PMU drivers.

Risks: none in behavior; this file is purely build routing, but it is the authoritative answer to “what object exists for which config symbol”.

Study notes: use it with Kconfig to determine reachability of any driver without reading code.

## `sources/bpf-next/drivers/perf/alibaba_uncore_drw_pmu.c`
Purpose: perf PMU driver for Alibaba DDR Sub-System Driveway uncore counters.

Important symbols/configuration: `struct ali_drw_pmu` tracks MMIO base, IRQ association, active events, event IDs, and a 16-bit `used_mask`; event IDs are exposed through `events/` sysfs attributes and parsed from `attr.config[7:0]`; counters live at `ALI_DRW_PMU_COMMON_COUNTERn`, cycle counting is a special event `0x80`; overflow IRQs are shared/tracked via global `ali_drw_pmu_irq` objects with refcounting and CPU-hotplug migration. PMU callbacks implement non-sampling, CPU-bound, mostly single-event semantics, with `PERF_PMU_CAP_NO_EXCLUDE`.

Dependencies: ACPI match IDs (`BABA5000`, legacy `ARMHD700`), perf core, CPU hotplug, IRQ affinity, MMIO register access, RCU/list/refcount infrastructure.

Integration role: registers a platform PMU named from the physical base (`ali_drw_<pa>>12`), shares IRQ handling across multiple PMU instances on the same interrupt, and exposes event/format/cpumask/identifier sysfs groups.

Risks: comments note an undesirable shared-IRQ situation with MPAM error IRQs; global lists plus RCU/mutex/refcount coordination are nontrivial; `event_init()` effectively disallows useful hardware grouping beyond one non-software event; cycle versus common-counter paths behave differently and need careful testing.

Study notes: the critical flow is `event_init/add/start` plus `ali_drw_pmu_isr()`. The driver disables all active counters during ISR servicing, updates overflowed events, then reenables non-stopped ones.

## `sources/bpf-next/drivers/perf/amlogic/Kconfig`
Purpose: Kconfig entry for the Amlogic DDR bandwidth PMU driver.

Important symbols/configuration: `config MESON_DDR_PMU` is a tristate gated by `ARCH_MESON || COMPILE_TEST`; help text describes DDR bandwidth/per-channel monitoring.

Dependencies: selected from the parent perf Kconfig via `source "drivers/perf/amlogic/Kconfig"`.

Integration role: build switch for the Amlogic PMU implementation under `drivers/perf/amlogic/`.

Risks: none in code behavior; scope is limited to feature gating.

Study notes: this symbol controls the composite object defined in the subdirectory Makefile.

## `sources/bpf-next/drivers/perf/amlogic/Makefile`
Purpose: Kbuild rules for the Amlogic perf PMU subdirectory.

Important symbols/configuration: `obj-$(CONFIG_MESON_DDR_PMU) += meson_ddr_pmu_g12.o`; that composite object is linked from `meson_ddr_pmu_core.o` and `meson_g12_ddr_pmu.o`.

Dependencies: `CONFIG_MESON_DDR_PMU`.

Integration role: ties the generic core and G12-family hardware backend into one module/object.

Risks: none beyond standard build wiring.

Study notes: this immediately tells you the architecture split: generic perf/core logic in one file, SoC-specific register implementation in another.

## `sources/bpf-next/drivers/perf/amlogic/meson_ddr_pmu_core.c`
Purpose: generic perf PMU framework for Amlogic DDR bandwidth monitoring, abstracted over a `dmc_hw_info` backend.

Important symbols/configuration: `struct ddr_pmu` contains the perf PMU, `dmc_info`, accumulated counters, CPU-hotplug node/state, and enable flag; event semantics use `attr.config` for counter ID and `config1/config2` as AXI-port bitmaps, capped by `MAX_AXI_PORTS_OF_CHANNEL=4`; `meson_ddr_perf_event_update()` merges previously accumulated IRQ-driven counts (`pmu->counters`) with current hardware snapshot; sysfs exposes `events/`, per-event `.unit`/`.scale`, `format/`, `cpumask`, and `identifier`. `meson_ddr_pmu_create()` sets up IRQ handling, CPU hotplug migration, event attribute tables, and perf registration.

Dependencies: SoC-specific API from `<soc/amlogic/meson_ddr_pmu.h>`: `struct dmc_info`, `struct dmc_hw_info`, counter IDs, channel counts, format attributes, and backend methods like `enable/disable/get_counters/set_axi_filter/irq_handler`.

Integration role: reusable core used by G12-family backends; it owns perf-facing policy while delegating register details to `hw_info`.

Risks: `ddr_perf_events_attrs` and `ddr_perf_format_attr_group.attrs` are global statics mutated at runtime, so multiple heterogeneous PMU instances would share sysfs attribute backing; per-event accumulation model depends on periodic/one-shot interrupt rearming in the backend; event counts are written directly to `event->count` rather than maintaining conventional delta/prev_count state.

Study notes: read alongside the platform header and `meson_g12_ddr_pmu.c`; the core assumes a small number of aggregate counters rather than generic programmable PMU slots.

## `sources/bpf-next/drivers/perf/amlogic/meson_g12_ddr_pmu.c`
Purpose: G12/G12B/SM1 hardware backend for the Amlogic DDR PMU core.

Important symbols/configuration: defines G12 monitor register offsets, PMU format attributes for AXI-port selectors (`config1` bits), timer/IRQ behavior, and three `dmc_hw_info` instances (`g12a_dmc_info`, `g12b_dmc_info`, `sm1_dmc_info`) with different `capability` bitmasks. Core hooks are `dmc_g12_counter_enable/disable`, `dmc_g12_set_axi_filter`, `dmc_g12_get_counters`, and `dmc_g12_irq_handler`; `dmc_g12_get_freq_quick()` derives DDR clock from PLL registers to program a 100ms timer window.

Dependencies: the generic core via `meson_ddr_pmu_create/remove()`, platform OF matching, MMIO access, and `meson_ddr_pmu.h`.

Integration role: supplies the SoC-specific register programming and DT match data for the generic DDR PMU core.

Risks: frequency calculation is quick-and-dirty and depends on PLL register interpretation; `dmc_g12_set_axi_filter()` checks `channel > chann_nr`, which permits `channel == chann_nr` and may be off by one if callers ever pass that value; typoed function name `dmc_g12_config_fiter` is harmless but signals low polish.

Study notes: the `capability` bitmasks directly drive format-attribute visibility in the core, so these constants effectively define the user-visible AXI source matrix per SoC.

## `sources/bpf-next/drivers/perf/apple_m1_cpu_pmu.c`
Purpose: ARM PMU backend for Apple M1/M2-family proprietary CPU PMUs, exposing them through the standard perf ARM PMU framework.

Important symbols/configuration: `M1_PMU_NR_COUNTERS=10`; a large `enum m1_pmu_events` captures known event codes plus synthetic filter bits in `config_base`; `m1_pmu_event_affinity[]` constrains which counters can count which events; `m1_pmu_perf_map` and `m1_pmu_pmceid_map` translate generic perf/PMUv3 events to Apple event IDs. Low-level helpers read/write Apple-specific system registers (`SYS_IMP_APL_*`), configure enable bits, PMIs, privilege filters, and event selectors. `m1_pmu_init()` fills an `arm_pmu` with Apple-specific implementations; four init variants distinguish Icestorm/Firestorm (47-bit effective counters) vs Blizzard/Avalanche (63-bit effective counters).

Dependencies: ARM perf core (`arm_pmu_device_probe`, `armpmu_*` helpers), Apple-specific sysreg definitions in `<asm/apple_m1_pmu.h>`, DT compatibles, and virtualization mode checks like `is_kernel_in_hyp_mode()`.

Integration role: plugs proprietary Apple PMUs into the generic ARM perf stack while preserving per-core-type naming and event constraints.

Risks: event knowledge is explicitly incomplete/experimental; hardcoded affinity tables are central to correctness; counters 0 and 1 are special/fixed; overflow handling assumes all active counters need refresh on any PMI; filtering guest/host modes depends on hypervisor mode and rejects unsupported exclusion patterns.

Study notes: the most important logic is the split between event mapping, counter-affinity allocation, and sysreg programming. The comments are unusually informative and worth treating as part of the design.

## `sources/bpf-next/drivers/perf/arm-cci.c`
Purpose: perf PMU driver for ARM CCI-400/CCI-500/CCI-550 interconnect PMUs.

Important symbols/configuration: `struct cci_pmu_model` encapsulates model-specific counter counts, counter stride, sysfs format/event attributes, event validation, optional special counter allocation, and optional counter-write workaround. CCI-400 uses one fixed cycle counter (`0xff` pseudo-event) plus programmable counters; CCI-5xx supports slave/master/global source encodings and needs `cci5xx_pmu_write_counters()` because power gating can block counter writes unless counters/global PMU are carefully enabled. Core perf methods allocate counters, validate event groups, reserve/free IRQ-backed hardware on first/last event, manage overflow interrupts, and expose `cpumask`, `format`, and `events` sysfs groups.

Dependencies: device tree compatibles, MMIO, shared IRQs, CPU hotplug, perf core, optional secure-access probe path via `platform_has_secure_cci_access()`, and compile-time suboptions `CONFIG_ARM_CCI400_PMU` / `CONFIG_ARM_CCI5xx_PMU`.

Integration role: single driver covering multiple CCI PMU generations with model tables chosen from DT or probed revision.

Risks: uses a global singleton `g_cci_pmu`, so the implementation is effectively single-instance; duplicate IRQ handling and shared interrupts add complexity; group validation simulates counter allocation but not full scheduling optimality; the deprecated compatible path depends on secure register access and revision probing.

Study notes: separate the generic perf plumbing from model-specific event encoding rules. The write-counter workaround for CCI-5xx is the most hardware-specific and easiest place for latent bugs.

## `sources/bpf-next/drivers/perf/arm-ccn.c`
Purpose: perf PMU driver for ARM CCN interconnects, supporting standard PMU events plus DT watchpoint-based events on mesh components.

Important symbols/configuration: topology is discovered by scanning CCN regions/components into `struct arm_ccn_component` arrays for nodes and XPs; `struct arm_ccn_dt` owns PMU counters, source bindings, comparison masks, optional hrtimer fallback, CPU affinity, and the `struct pmu`. Event encoding packs node/xp/type/event/port/vc/dir/mask into `attr.config`, with `config1/config2` holding compare values; sysfs exposes `format`, a large `events` catalog, editable `cmp_mask` presets, and `cpumask`. Event allocation reserves both a global DT counter and a per-source PMU event slot or XP watchpoint slot; overflow is handled by IRQ if available or a periodic hrtimer otherwise.

Dependencies: perf core, platform IRQ/MMIO, IDA, hrtimer, CPU hotplug, and CCN hardware register layout.

Integration role: maps complex CCN topology and watchpoint machinery into perf events that userspace can request with structured config fields.

Risks: event semantics are intricate, especially node events that are actually XP watchpoints; CPU context is forcibly pinned to one chosen CPU to fit perf core assumptions; fallback timer polling trades correctness/latency against lack of interrupts; topology and PMU state management rely on many register-field conventions and mutable global event tables populated at module init.

Study notes: understand the config-field packing macros first, then trace `arm_ccn_pmu_event_init()` and `arm_ccn_pmu_event_config()`. This driver is more like a topology-aware event router than a simple counter block wrapper.
