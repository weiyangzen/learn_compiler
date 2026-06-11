## `sources/bpf-next/drivers/scsi/wd719x.c`
- Purpose: PCI SCSI HBA driver for WD7193/7197/7296; translates `scsi_cmnd` into hardware SCBs, boots controller firmware, and handles interrupts/reset paths.
- Key symbols/config: `wd719x_queuecommand()`, `wd719x_chip_init()`, `wd719x_direct_cmd()`, `wd719x_interrupt()`, `wd719x_board_found()`, `wd719x_pci_probe()`; firmware names are hard-coded as `wd719x-wcs.bin` and `wd719x-risc.bin`.
- Dependencies/integration: builds on SCSI midlayer (`scsi_host_template`, EH callbacks), PCI/MMIO/DMA APIs, EEPROM helper `eeprom_93cx6`, and the packed hardware ABI from [`wd719x.h`](sources/bpf-next/drivers/scsi/wd719x.h).
- Risks: abort/reset paths are explicitly called out as flawed; tagged queueing is disabled/TODO; firmware boot is timing/poll heavy; interrupt completion scans `active_scbs` linearly; the SCB lookup in `wd719x_interrupt()` can use an uninitialized `scb` if no match is found.
- Study notes: trace lifecycle `queuecommand -> dma_map -> active_scbs -> interrupt_SCB -> wd719x_finish_cmd`; EEPROM defaults materially affect bus width/sync/tag behavior; host reset fully reboots the RISC rather than doing fine-grained recovery.

## `sources/bpf-next/drivers/scsi/wd719x.h`
- Purpose: hardware contract for the WD719x driver: SCB layout, register map, firmware command opcodes, EEPROM/header formats, and per-host state.
- Key symbols/config: `struct wd719x_scb` is a packed DMA-facing descriptor with inline SG array `sg_list[WD719X_SG]`; `struct wd719x_host_param` mirrors EEPROM/RISC host parameters; `union wd719x_regs` decodes interrupt/status words.
- Dependencies/integration: consumed directly by [`wd719x.c`](sources/bpf-next/drivers/scsi/wd719x.c); uses Linux endianness types (`__le32`, `__le16`) and SCSI/DMA-visible packed structs.
- Risks: layout is extremely ABI-sensitive because the controller DMA-reads `struct wd719x_scb`; any field/order/alignment change is hardware-breaking. `WD719X_SG` of 255 makes each per-command private area large.
- Study notes: read this header first when following register accesses; command/status/error constants explain almost every magic value in the C file.

## `sources/bpf-next/drivers/scsi/xen-scsifront.c`
- Purpose: Xen paravirtual SCSI frontend; marshals Linux SCSI commands into Xen ring requests/grant references and handles backend responses, reset/abort forwarding, suspend/resume, and Xenbus hotplug state.
- Key symbols/config: `struct vscsifrnt_shadow` tracks one in-flight request plus grant refs; `struct vscsifrnt_info` owns ring/IRQ/shadow tables; core flows are `scsifront_queuecommand()`, `map_data_for_request()`, `scsifront_do_request()`, `scsifront_do_response()`, and Xenbus callbacks.
- Dependencies/integration: ties together SCSI midlayer, Xen ring macros, grant-table APIs, Xenbus state machine, runtime hotplug of `scsi_device`s, and backend feature negotiation via `feature-sg-grant`.
- Risks: `scsifront_get_rqid()` clears the first free bit before checking bounds, so an empty bitmap can produce an out-of-range clear; `scsifront_do_response()` dereferences `info->shadow[rqid]` before NULL-checking it; correctness depends heavily on lock ordering between `host_lock`, `shadow_lock`, waitqueues, and backend behavior.
- Study notes: this is essentially a transport adapter with two planes: fast path CDB I/O over the ring, and synchronous EH/hotplug control via Xenbus and waitqueues.

## `sources/bpf-next/drivers/scsi/zalon.c`
- Purpose: thin PA-RISC frontend that resets/configures HP Zalon hardware and then hands most SCSI work to the generic `ncr53c8xx` core.
- Key symbols/config: `zalon720_chip` describes chip capabilities; `zalon_probe()` programs reset/interrupt registers, populates `struct ncr_device`, calls `ncr_attach()`, then registers IRQ and SCSI host.
- Dependencies/integration: depends on PA-RISC GSC bus/IRQ support and the NCR 53c8xx subsystem (`ncr_attach`, `ncr53c8xx_intr`, `ncr53c8xx_release`).
- Risks: `ioremap()` result is used without a NULL check; the mapped Zalon register window is not visibly unmapped on remove/failure in this file; version-specific quirks are only logged, not handled.
- Study notes: this file is mostly board glue; real protocol/queueing logic lives in the NCR core, not here.

## `sources/bpf-next/drivers/scsi/zorro7xx.c`
- Purpose: Amiga Zorro bus probe/remove wrapper for NCR53C710-based controllers, delegating controller behavior to the `53c700` core.
- Key symbols/config: `zorro7xx_driver_data[]` provides board-specific offsets; `zorro7xx_init_one()` reserves the Zorro device, maps registers, fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, then requests the shared IRQ.
- Dependencies/integration: uses Zorro bus APIs, Amiga interrupt line `IRQ_AMIGA_PORTS`, and the `53c700` library for SCSI host implementation.
- Risks: `zorro7xx_scsi_driver_template.name` is mutated globally per device type; shared Zorro IDs/offset assumptions are board-specific and lightly validated; mapping/unmapping paths depend on address-space heuristics (`> 0x01000000`).
- Study notes: the file’s real value is the board table and address mapping logic; the NCR core does the heavy lifting after `NCR_700_detect()` succeeds.

## `sources/bpf-next/drivers/scsi/zorro_esp.c`
- Purpose: Amiga Zorro front-end for NCR53C9x/ESP controllers with several board-specific DMA engines (Blizzard, CyberStorm, Fastlane).
- Key symbols/config: per-board DMA register structs; per-board `esp_driver_ops` tables; `zorro_esp_probe()` selects board data, maps ESP and DMA registers, allocates `command_block`, and registers with `scsi_esp_register()`.
- Dependencies/integration: plugs into the shared ESP SCSI core (`esp_scsi.h`), Zorro bus, DMA API, and Amiga shared IRQ line; `zorro_esp_priv` carries board-specific shadow state like Fastlane DMA control.
- Risks: many DMA paths encode board quirks directly (address shifting, write-bit conventions, Zorro II vs III assumptions); one Zorro ID is overloaded and corrected heuristically at probe time; comments explicitly note unsupported/partial cases like Oktagon PDMA.
- Study notes: read by board family: generic ESP MMIO helpers first, then board-specific `send_*_dma_cmd()` implementations, then `zorro_esp_probe()` dispatch logic.

## `sources/bpf-next/drivers/sh/Kconfig`
- Purpose: top-level Kconfig menu for SuperH/SH-Mobile drivers.
- Key symbols/config: includes only `drivers/sh/intc/Kconfig` under the menu.
- Dependencies/integration: acts as the menu root for SH driver subtree selection.
- Risks: none in logic; it is purely structural.
- Study notes: use this file only to locate the SH driver configuration entry points.

## `sources/bpf-next/drivers/sh/Makefile`
- Purpose: build orchestration for SH-specific drivers.
- Key symbols/config: always builds `pm_runtime.o`; conditionally includes `intc/`, `clk/` when `!CONFIG_COMMON_CLK && CONFIG_HAVE_CLK`, and `maple/`.
- Dependencies/integration: shows that this subtree contains both legacy SH clock code and Dreamcast Maple support.
- Risks: the `ifneq ($(CONFIG_COMMON_CLK),y)` guard means these legacy SH clocks are mutually exclusive with common clock framework builds.
- Study notes: this is the quickest way to see which SH subsystems are legacy-only.

## `sources/bpf-next/drivers/sh/clk/Makefile`
- Purpose: build file for legacy SH clock framework pieces.
- Key symbols/config: always builds `core.o`; adds `cpg.o` when `CONFIG_SH_CLK_CPG`.
- Dependencies/integration: confirms `core.c` is the base framework and `cpg.c` is an optional helper layer.
- Risks: none beyond legacy/common-clock split from parent Makefile.
- Study notes: useful for understanding layering before reading the clock sources.

## `sources/bpf-next/drivers/sh/clk/core.c`
- Purpose: legacy SH clock framework implementing registration, parent/child topology, enable/disable refcounting, rate propagation, mapping of clock registers, and simple suspend/resume restoration.
- Key symbols/config: global `clock_list`, `root_clks`, `allow_disable`; APIs like `clk_register()`, `clk_enable()`, `clk_disable()`, `clk_set_rate()`, `clk_set_parent()`, `recalculate_root_clocks()`, and rate-rounding helpers.
- Dependencies/integration: uses `struct clk`/`struct sh_clk_ops` from `linux/sh_clk.h`, cpufreq frequency tables, syscore resume hooks, and I/O mappings via `struct clk_mapping`.
- Risks: custom legacy API, not CCF; mutable global clock lists under mixed spinlock/mutex protection; mapping lifetime is manual; boot-time `allow_disable` suppresses hardware disables until late init.
- Study notes: the framework is tree-based: mapping setup on register, recursive rate propagation on parent/rate changes, and refcounted parent enable/disable chaining.

## `sources/bpf-next/drivers/sh/clk/cpg.c`
- Purpose: helper implementations for SH Clock Pulse Generator blocks: MSTP gates, divider clocks, reparentable dividers, and FSI divider clocks.
- Key symbols/config: `sh_clk_mstp_register()`, `sh_clk_div[4|6]_register*()`, `sh_clk_fsidiv_register()`; ops tables `sh_clk_mstp_clk_ops`, `sh_clk_div_*_ops`; `CPG_CKSTP_BIT` gate semantics.
- Dependencies/integration: extends the core clock framework in [`core.c`](sources/bpf-next/drivers/sh/clk/core.c), expects `struct clk` fields like `enable_reg`, `status_reg`, `parent_table`, `div_mask`, and `arch_flags` to be prepopulated by platform code.
- Risks: `sh_clk_div_register_ops()` allocates one freq-table slab for all clocks and never frees it here; `sh_clk_div4_set_parent()` uses a documented heuristic (`CLK_ENABLE_ON_INIT`) instead of an explicit parent selector; low-level `__raw_*` access is used in FSI-DIV path.
- Study notes: MSTP is simple bit gating; the divider helpers are more interesting because they rebuild cpufreq-style tables dynamically from divisor/multiplier metadata.

## `sources/bpf-next/drivers/sh/intc/Kconfig`
- Purpose: configuration options for the SH interrupt-controller subsystem.
- Key symbols/config: `SH_INTC` selects `IRQ_DOMAIN`; optional features are `INTC_USERIMASK`, `INTC_BALANCING`, and `INTC_MAPPING_DEBUG`.
- Dependencies/integration: feature gating directly matches optional source files in `drivers/sh/intc/Makefile`.
- Risks: feature availability is architecture-specific (`CPU_SH4A`, `CPU_SHX3`, `DEBUG_FS`, SMP).
- Study notes: read this before the source files to understand why `userimask`, `balancing`, and debugfs code may be absent.

## `sources/bpf-next/drivers/sh/intc/Makefile`
- Purpose: build list for the SH INTC subsystem.
- Key symbols/config: always builds `access.o chip.o core.o handle.o irqdomain.o virq.o`; conditionally adds `balancing.o`, `userimask.o`, and `virq-debugfs.o`.
- Dependencies/integration: shows the subsystem split between register access, irq-chip behavior, registration, IRQ-domain support, and subgroup/VIRQ handling.
- Risks: none in logic.
- Study notes: this file mirrors the subsystem architecture cleanly.

## `sources/bpf-next/drivers/sh/intc/access.c`
- Purpose: register accessor layer for INTC/INTC2 hardware: physical-to-virtual register lookup, bitfield extraction/insertion, and size-specific read/write/modify helpers.
- Key symbols/config: `intc_phys_to_virt()`, `intc_get_reg()`, `intc_set_field_from_handle()`, `intc_get_field_from_handle()`; function-pointer tables `intc_reg_fns`, `intc_enable_fns`, `intc_disable_fns`, `intc_enable_noprio_fns`.
- Dependencies/integration: consumed throughout the INTC subsystem via encoded “handle” values from [`internals.h`](sources/bpf-next/drivers/sh/intc/internals.h).
- Risks: `intc_get_reg()` ends in `BUG()` if a register was not pre-registered; modify helpers only disable local IRQs, so correctness assumes that is sufficient for the target register access pattern.
- Study notes: the encoded-handle design is central: width/shift/mode/function/address index are all packed into one integer and decoded here.

## `sources/bpf-next/drivers/sh/intc/balancing.c`
- Purpose: optional hardware IRQ auto-distribution support for SH-X3-style balancing-capable controllers.
- Key symbols/config: per-IRQ `dist_handle[]`; `intc_balancing_enable()`, `intc_balancing_disable()`, and `intc_set_dist_handle()`.
- Dependencies/integration: hooks into generic enable/disable paths in [`chip.c`](sources/bpf-next/drivers/sh/intc/chip.c) and derives distribution register handles from mask-register metadata.
- Risks: no-op if the IRQ/controller lacks a distribution register; behavior depends entirely on correct descriptor metadata.
- Study notes: this is deliberately small because it piggybacks on the generic handle/register-function machinery.

## `sources/bpf-next/drivers/sh/intc/chip.c`
- Purpose: `irq_chip` implementation for SH INTC IRQs: enable/disable, mask+ack, affinity, type/sense programming, and priority updates.
- Key symbols/config: `_intc_enable()`, `intc_disable()`, `intc_mask_ack()`, `intc_set_priority()`, `intc_set_type()`, and exported `intc_irq_chip`.
- Dependencies/integration: depends on descriptor lookup and handle tables from [`internals.h`](sources/bpf-next/drivers/sh/intc/internals.h), access helpers from [`access.c`](sources/bpf-next/drivers/sh/intc/access.c), and optional balancing.
- Risks: `intc_mask_ack()` writes inverted bit masks directly based on handle encoding and assumes register width/function are consistent; IRQ sense support is intentionally partial and build-conditional.
- Study notes: most “policy” lives here: priority semantics, wake/affinity interaction, and translation from Linux IRQ types to controller sense-field encodings.

## `sources/bpf-next/drivers/sh/intc/core.c`
- Purpose: subsystem core for registering interrupt controllers, mapping vectors to Linux IRQs, constructing per-controller state, and restoring controller state across suspend/resume.
- Key symbols/config: global `intc_list`, `intc_big_lock`, `default_prio_level`; `register_intc_controller()`, `intc_register_irq()`, `intc_suspend()/resume()`, `intc_subsys`, and device/syscore registration.
- Dependencies/integration: consumes platform-provided `struct intc_desc` / `struct intc_hw_desc`, builds IRQ domains, installs `irq_chip`s, populates radix-tree translation tables, and cooperates with subgroup/VIRQ code.
- Risks: heavy init-time complexity and many manual allocations/mappings; several arrays are sized from descriptor metadata and must match handle encoding assumptions; error unwinding is nontrivial.
- Study notes: this is the central file to understand controller bring-up. Read it with [`handle.c`](sources/bpf-next/drivers/sh/intc/handle.c) and [`virq.c`](sources/bpf-next/drivers/sh/intc/virq.c).

## `sources/bpf-next/drivers/sh/intc/handle.c`
- Purpose: translates descriptor metadata into encoded mask/priority/sense/ack “handles” and provides bulk enable/disable helpers for enum IDs and groups.
- Key symbols/config: `intc_get_mask_handle()`, `intc_get_prio_handle()`, `intc_get_sense_handle()`, `intc_set_ack_handle()`, `intc_get_ack_handle()`, `intc_enable_disable_enum()`.
- Dependencies/integration: sits between static controller descriptors and runtime register access; uses group metadata to fall back from per-source to grouped control.
- Risks: correctness depends on descriptor tables being internally consistent; many helper paths recurse through group IDs and silently return 0 when no mapping exists.
- Study notes: this file explains where the encoded handles used everywhere else actually come from.

## `sources/bpf-next/drivers/sh/intc/internals.h`
- Purpose: private subsystem header defining encoded-handle bit layout, core internal structs, SMP register addressing helpers, and inter-file prototypes.
- Key symbols/config: `_INTC_MK` and `_INTC_SHIFT/WIDTH/FN/MODE/ADDR_*`; `struct intc_desc_int`, `struct intc_map_entry`, `struct intc_subgroup_entry`; `INTC_REG()` / `SMP_NR()` macros.
- Dependencies/integration: shared by all INTC source files; wraps Linux IRQ-domain, radix-tree, and bus/device types.
- Risks: handle packing only leaves 8 bits each for enable/disable register indices, which is why `core.c` enforces `k <= 256`.
- Study notes: this header is the subsystem’s internal ABI; reading it early makes the rest of the files much easier.

## `sources/bpf-next/drivers/sh/intc/irqdomain.c`
- Purpose: IRQ-domain setup for SH INTC controllers, with a generic vector-to-hwirq translator.
- Key symbols/config: `intc_evt_xlate()` translates event vectors through `evt2irq()`; `intc_irq_domain_init()` chooses linear vs tree domains.
- Dependencies/integration: called from controller registration in [`core.c`](sources/bpf-next/drivers/sh/intc/core.c); relies on platform `evt2irq()` semantics.
- Risks: the linear-domain fast path only applies when IRQ numbering is dense and zero-based; otherwise the code falls back to the slower tree domain.
- Study notes: small but important for how platform exception vectors enter the generic IRQ core.

## `sources/bpf-next/drivers/sh/intc/userimask.c`
- Purpose: optional userspace-accessible interrupt masking support via a shadowed hardware register exposed under the INTC bus root device.
- Key symbols/config: global `uimask`; sysfs attribute `userimask`; `register_intc_userimask()` maps the register and enables the feature.
- Dependencies/integration: uses the synthetic `intc_subsys` bus from [`core.c`](sources/bpf-next/drivers/sh/intc/core.c) and the default priority level API to validate requested levels.
- Risks: only lower-than-default priority levels are accepted; the register write uses a magic `0xa5 << 24` unlock pattern with no abstraction.
- Study notes: this is a narrowly scoped feature file, mostly relevant for specialized userspace IRQ control.

## `sources/bpf-next/drivers/sh/intc/virq-debugfs.c`
- Purpose: optional debugfs dump of IRQ-to-INTC-enum mappings, mainly for subgroup/virtual IRQ debugging.
- Key symbols/config: `intc_irq_xlate_show()` and `intc_irq_xlate_init()` create `debugfs/intc_irq_xlate`.
- Dependencies/integration: reads mapping state from `intc_irq_xlate_get()` in [`virq.c`](sources/bpf-next/drivers/sh/intc/virq.c).
- Risks: assumes mapping table entries exist for IRQ indices iterated; debug-only, so failure just loses visibility.
- Study notes: useful when validating descriptor-to-IRQ wiring, especially subgroup VIRQs.

## `sources/bpf-next/drivers/sh/intc/virq.c`
- Purpose: support for virtual IRQ subgroups by allocating child IRQ descriptors that chain off a physical parent IRQ and test subgroup status bits in software.
- Key symbols/config: global `intc_irq_xlate[]`; `intc_irq_lookup()`, `intc_subgroup_init()`, `intc_finalize()`, `intc_virq_handler()`, and subgroup radix-tree tagging with `INTC_TAG_VIRQ_NEEDS_ALLOC`.
- Dependencies/integration: cooperates with controller registration in [`core.c`](sources/bpf-next/drivers/sh/intc/core.c) and encoded handle accessors from [`access.c`](sources/bpf-next/drivers/sh/intc/access.c).
- Risks: chained-IRQ setup is dynamic and stateful; subgroup allocation can fail when IRQ descriptors run out; radix-tree replacement and handler-data wiring must stay consistent.
- Study notes: this is the most specialized INTC file; focus on how subgroup enum IDs are initially tagged, later allocated real IRQs, then dispatched from the parent handler.

## `sources/bpf-next/drivers/sh/maple/Makefile`
- Purpose: build file for Dreamcast Maple bus support.
- Key symbols/config: builds `maple.o` when `CONFIG_MAPLE` is enabled.
- Dependencies/integration: indicates the subsystem is monolithic in this subtree.
- Risks: none.
- Study notes: only one implementation file exists here.

## `sources/bpf-next/drivers/sh/maple/maple.c`
- Purpose: Dreamcast Maple bus core implementing DMA queue construction, device discovery/hotplug polling, bus/driver registration, and interrupt-driven completion processing.
- Key symbols/config: workqueue handlers `maple_dma_handler()` / `maple_vblank_handler()`, queues `maple_waitq`/`maple_sentq`, packet API `maple_add_packet()`, discovery helpers `maple_attach_driver()`/`maple_response_*()`, and subsystem init `maple_bus_init()`.
- Dependencies/integration: uses SH/Dreamcast MMIO/DMA/interrupt machinery, a custom `maple_bus_type`, and per-device command buffers/receive buffers allocated from a slab cache.
- Risks: many globals and state flags (`started`, `scanning`, `fullscan`, `checked[]`, `empty[]`) drive discovery; DMA buffer management is manual; device hotplug logic mixes polling, interrupts, and workqueues; error handling is pragmatic rather than minimal.
- Study notes: the core loop is `queue packets -> build DMA block -> start DMA -> IRQ/workqueue completion -> interpret Maple response -> attach/detach/reschedule`.

## `sources/bpf-next/drivers/sh/pm_runtime.c`
- Purpose: minimal SH runtime-PM hookup that installs a default PM domain for platform devices using PM-clk helpers.
- Key symbols/config: `default_pm_domain`, `platform_bus_notifier`, and `sh_pm_runtime_init()` with `core_initcall`.
- Dependencies/integration: relies on generic PM domain / PM clock infrastructure and applies it to `platform_bus_type`.
- Risks: intentionally thin; behavior is mostly delegated to `USE_PM_CLK_RUNTIME_OPS` and `USE_PLATFORM_PM_SLEEP_OPS`.
- Study notes: this is integration glue, not a full PM implementation.

## `sources/bpf-next/drivers/siox/Kconfig`
- Purpose: configuration menu for Eckelmann SIOX bus support.
- Key symbols/config: `SIOX` enables the core; `SIOX_BUS_GPIO` enables the GPIO-backed master driver.
- Dependencies/integration: maps directly to `siox-core.o` and `siox-bus-gpio.o`.
- Risks: none in logic.
- Study notes: confirms the subsystem is split into a generic core plus a GPIO transport.

## `sources/bpf-next/drivers/siox/Makefile`
- Purpose: build file for the SIOX subsystem.
- Key symbols/config: `siox-core.o` under `CONFIG_SIOX`, `siox-bus-gpio.o` under `CONFIG_SIOX_BUS_GPIO`.
- Dependencies/integration: mirrors the Kconfig split between framework and bus-master implementation.
- Risks: none.
- Study notes: useful for seeing that the GPIO driver depends on the core, not vice versa.

## `sources/bpf-next/drivers/siox/siox-bus-gpio.c`
- Purpose: GPIO-based SIOX master implementation that bit-bangs the four signal lines and registers a `siox_master`.
- Key symbols/config: `struct siox_gpio_ddata`; timing knobs `siox_clkhigh_ns`, `siox_loadhigh_ns`, `siox_bytegap_ns`; core transfer routine `siox_gpio_pushpull()`; DT match `"eckelmann,siox-gpio"`.
- Dependencies/integration: consumes the core master API from [`siox.h`](sources/bpf-next/drivers/siox/siox.h), GPIO descriptor API, platform driver model, and devm-managed master registration.
- Risks: `siox_loadhigh_ns` and `siox_bytegap_ns` default to zero here; the driver hard-codes `busno = 0`; timing is pure busy-wait `ndelay()`, so CPU cost and timing quality depend on platform.
- Study notes: protocol detail to remember: `dout` is logically inverted, and set/get buffers are aligned from the end of the transfer window.

## `sources/bpf-next/drivers/siox/siox-core.c`
- Purpose: SIOX framework core handling bus/device registration, polling thread, protocol framing, status/error tracking, sysfs exposure, and driver binding.
- Key symbols/config: status bits `SIOX_STATUS_*`; `siox_poll()` is the protocol engine; `siox_master_register()/unregister()`, `siox_device_add()/remove()`, `__siox_driver_register()`, and bus/device types define the framework surface.
- Dependencies/integration: works with master implementations via `pushpull`, exposes devices/drivers on `siox_bus_type`, uses sysfs notifications heavily, and emits tracepoints from `trace/events/siox.h`.
- Risks: single polling thread per master with mutable shared buffer; devices are appended/removed while sizes of the aggregate bus buffer are recalculated; watchdog behavior intentionally stops “petting” downstream devices after sync errors, which can cascade disconnect state.
- Study notes: protocol semantics matter: device sync is inferred from counter/type bits, while “connected” additionally requires watchdog health. The bus buffer is a concatenation of all device status/data windows.

## `sources/bpf-next/drivers/siox/siox.h`
- Purpose: private header for SIOX master implementations, exposing `struct siox_master` and master allocation/registration helpers.
- Key symbols/config: `struct siox_master` contains transport callbacks, polling state, aggregate buffers, and device list; helper APIs include `siox_master_alloc()`, `devm_siox_master_alloc()`, `siox_master_register()`, and `devm_siox_master_register()`.
- Dependencies/integration: bridges generic kernel device lifetime with SIOX framework logic in [`siox-core.c`](sources/bpf-next/drivers/siox/siox-core.c).
- Risks: this struct is partly driver-owned and partly framework-owned; implementations must initialize only the documented fields before registration.
- Study notes: treat it as the transport-side ABI for writing new SIOX masters.

## `sources/bpf-next/drivers/slimbus/Kconfig`
- Purpose: configuration entry for SLIMbus framework and Qualcomm NGD controller support.
- Key symbols/config: `SLIMBUS` core; `SLIM_QCOM_NGD_CTRL` controller with dependency chain on IOMEM, DMA engine, networking, Qualcomm remoteproc/PDR/QMI helpers.
- Dependencies/integration: indicates the core framework is generic, while controller support is optional and platform-specific.
- Risks: Qualcomm controller enablement has a relatively strict dependency matrix.
- Study notes: useful mainly to separate framework code from controller backends.

## `sources/bpf-next/drivers/slimbus/Makefile`
- Purpose: build file for SLIMbus framework and Qualcomm NGD controller.
- Key symbols/config: `slimbus.o` is composed of `core.o messaging.o sched.o stream.o`; `slim-qcom-ngd-ctrl.o` is built from `qcom-ngd-ctrl.o`.
- Dependencies/integration: shows the framework split between device/core, messaging, scheduling, and stream handling, though only part of that is visible here.
- Risks: none.
- Study notes: confirms `core.c` and `messaging.c` are just two pieces of a larger framework.

## `sources/bpf-next/drivers/slimbus/core.c`
- Purpose: SLIMbus bus core implementing bus/device/driver registration, device matching, device enumeration from DT or runtime report-present events, logical-address management, and device status transitions.
- Key symbols/config: `slimbus_bus`, `__slim_driver_register()`, `slim_register_controller()`, `slim_unregister_controller()`, `slim_get_device()`, `slim_device_report_present()`, `slim_get_logical_addr()`, and `slim_report_absent()`.
- Dependencies/integration: ties `struct slim_controller`, `struct slim_device`, DT child parsing, runtime PM around report-present, logical-address allocation via `ida`, and transaction state from the controller.
- Risks: controller registration only sets up framework state and child devices, not a Linux `device` for the controller itself; logical-address ownership depends on whether the controller supplies `get_laddr`/`set_laddr`; error paths often convert failures to `-EPROBE_DEFER`.
- Study notes: there are two discovery models: static OF child registration and dynamic runtime enumeration via `REPORT_PRESENT`.

## `sources/bpf-next/drivers/slimbus/messaging.c`
- Purpose: messaging/transaction layer for SLIMbus value/info transfers and generic controller-originated message sends, including TID allocation and synchronous completion handling.
- Key symbols/config: `slim_msg_response()`, `slim_alloc_txn_tid()`, `slim_free_txn_tid()`, `slim_do_transfer()`, `slim_xfer_msg()`, plus convenience APIs `slim_read()`, `slim_readb()`, `slim_write()`, `slim_writeb()`.
- Dependencies/integration: depends on controller callbacks like `xfer_msg`, runtime PM, transaction IDR state, and message layout helpers/macros from internal `slimbus.h`.
- Risks: runtime-PM voting is carefully skipped for clock-pause sequencing and otherwise tied to TID lifecycle; timeout handling explicitly frees TIDs and can race with late responses; sanity checks cap value/info transfers at 16 bytes and 0xC00 offset.
- Study notes: the important split is between raw controller transactions (`slim_do_transfer`) and higher-level value/info element access (`slim_xfer_msg` + read/write wrappers).
