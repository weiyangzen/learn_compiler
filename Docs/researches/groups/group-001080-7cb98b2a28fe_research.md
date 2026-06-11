## `sources/bpf-next/drivers/bus/ti-sysc.c`
Purpose: TI interconnect target wrapper driver for OMAP/AM/DRA SoCs. It owns wrapper register parsing, clock/reset control, runtime PM, suspend/resume, child population, and a large quirk layer for module-specific behavior.

Important symbols/configuration: `struct sysc` is the per-device state carrier; `struct sysc_capabilities` and `struct sysc_regbits` describe register layouts by compatible; `sysc_revision_quirks[]` maps base/revision/register layout to quirk bitmasks and names; `sysc_match[]` binds DT compatibles like `ti,sysc-omap2`, `ti,sysc-omap4`, `ti,sysc-pruss`; DTS properties parsed here include `clock-names`, `ti,sysc-mask`, `ti,sysc-midle`, `ti,sysc-sidle`, `ti,syss-mask`, `ti,sysc-delay-us`, `ti,hwmods`, and boolean quirk flags.

Dependencies: deep use of Linux clock/reset/runtime-PM/device-tree/platform APIs, `linux/platform_data/ti-sysc.h`, and `dt-bindings/bus/ti-sysc.h`. It also depends on SoC identification via `soc_device_match()` and CPU PM notifiers for context-loss restoration.

Integration role: `sysc_probe()` builds module state in phases: detect SoC/static policy, parse DT/module ranges/registers, derive capability masks/idlemodes, discover clocks/resets, apply early/revision quirks, initialize the module, enable runtime PM, populate child platform devices, and optionally schedule deferred idle. Child devices inherit clock aliases via a platform bus notifier, and parent-child runtime PM is mediated by `sysc_child_runtime_suspend/resume()`.

Risks: this file is quirk-dense and ordering-sensitive. Early/base-address quirks must run before revision reads; some reset flows require optional clocks or device-private pre/post-reset callbacks; 16-bit register access is special-cased for I2C revision registers; context-loss detection assumes `SYSCONFIG` changes after loss; global `sysc_soc` state and notifier-managed lists add cross-instance coupling. Bugs here can break reset/idle behavior across many unrelated TI IP blocks.

Study notes: trace `sysc_probe() -> sysc_init_module() -> sysc_enable_module()/sysc_reset()` first. Then study quirk attachment in `sysc_init_early_quirks()`, `sysc_init_revision_quirks()`, and `sysc_init_module_quirks()`. The PM model is split between direct wrapper control and legacy platform callbacks, with deferred idle used to preserve early console / no-reset-on-init cases.

## `sources/bpf-next/drivers/bus/ts-nbus.c`
Purpose: bit-banged GPIO bus driver for Technologic Systems NBUS on TS-4600 boards, used to talk to FPGA peripherals.

Important symbols/configuration: `struct ts_nbus` stores PWM plus GPIOs for `data[8]`, `csn`, `txrx`, `strobe`, `ale`, `rdy`; exported APIs `ts_nbus_read()` and `ts_nbus_write()` perform 16-bit register transactions using 8-bit transfers; DT GPIO names are `ts,data`, `ts,csn`, `ts,txrx`, `ts,strobe`, `ts,ale`, `ts,rdy`.

Dependencies: GPIO consumer API, PWM API, OF platform population, and external consumers through `<linux/ts-nbus.h>`. Probe also requires a valid PWM period and enables the PWM fully before child population.

Integration role: the driver initializes bus GPIOs, starts the FPGA through PWM, stores `ts_nbus` in device drvdata, and then calls `of_platform_populate()` so child peripherals can retrieve the parent bus handle. Transactions serialize on `mutex lock`, toggle bus direction with `ts_nbus_set_direction()`, and use `rdy` polling for completion.

Risks: read/write completion loops are unbounded and lack timeout handling; GPIO direction changes ignore return values; `ts_nbus_remove()` only disables PWM and does not depopulate children. The protocol assumes exactly 8 data GPIOs and MSB-first 16-bit transfers.

Study notes: `ts_nbus_read()` and `ts_nbus_write()` are the protocol core. `ale` distinguishes address vs value cycles, `txrx` selects direction, `csn`/`strobe` drive transaction framing, and `rdy` is the only hardware completion signal.

## `sources/bpf-next/drivers/bus/uniphier-system-bus.c`
Purpose: configures Socionext UniPhier system bus controller bank windows from DT `ranges`, then populates child devices once bus decoding is programmed.

Important symbols/configuration: `struct uniphier_system_bus_priv` holds MMIO base and 8 bank descriptors; register programming centers on `UNIPHIER_SBC_BASE` plus per-bank stride; `uniphier_system_bus_add_bank()` normalizes/ranges-aligns each mapping and computes a power-of-two mask; compatible is `socionext,uniphier-system-bus`.

Dependencies: OF range parsing, platform MMIO mapping, and child population via `of_platform_default_populate()`.

Integration role: `probe()` parses each `ranges` entry, converts `bus_addr` high bits into bank number, validates bank uniqueness and 32-bit addressability, checks bank overlap, applies boot-swap correction (`bank0`/`bank1` exchange when hardware indicates swapped CS lines), writes SBC base registers, and then instantiates downstream devices.

Risks: only 8 banks are supported; addresses above `U32_MAX` are rejected; bank enable semantics are hardware-specific and bank0/1 cannot truly be disabled, so dummy `0xffffffff` must be written when unused. Misdescribed DT ranges can cause overlap rejection or incorrect decode windows.

Study notes: the main reasoning is in `uniphier_system_bus_add_bank()` and `uniphier_system_bus_set_reg()`. Resume simply replays register programming, so the driver treats hardware state as non-persistent across suspend.

## `sources/bpf-next/drivers/bus/vexpress-config.c`
Purpose: Versatile Express configuration-bus bridge. It exposes sysreg-backed config functions as per-device `regmap`s and populates config-bus children hanging off the bridge.

Important symbols/configuration: `struct vexpress_syscfg` owns MMIO base and a list of active config functions; `struct vexpress_syscfg_func` stores one or more prebuilt `SYS_CFGCTRL_*` templates derived from DT topology and `arm,vexpress-sysreg,func`; `devm_regmap_init_vexpress_config()` is the public entry point child devices use to obtain a regmap through the bridge.

Dependencies: regmap core, OF topology properties (`arm,vexpress,site`, `position`, `dcc`, `arm,vexpress-sysreg,func`, `arm,vexpress,config-bridge`), platform MMIO mapping, and scheduling primitives for long-running config transactions.

Integration role: `vexpress_syscfg_probe()` establishes bridge ops in parent drvdata, detects the master site from hardware, optionally validates DT `arm,hbi`, then populates `arm,vexpress,config-bus` children that reference the current bridge parent. Regmap reads/writes become `vexpress_syscfg_exec()` transactions against `SYS_CFGDATA/CTRL/STAT`.

Risks: transactions are serialized by a global mutex, not per-device; execution can sleep or busy-wait depending on IRQ state; a stuck `SYS_CFGCTRL_START` or missing `COMPLETE` bit yields `-EBUSY`/`-ETIMEDOUT`; the `arm,vexpress-energy` compatibility quirk rewrites templates for legacy DT layouts. There is also list bookkeeping around `regmap_exit()` that must stay consistent with per-function allocations.

Study notes: the critical path is `devm_regmap_init_vexpress_config()` -> `vexpress_syscfg_regmap_init()` -> `regmap_init(..., reg_read/reg_write)`. The bridge is small, but it turns an odd bus protocol into a generic register API for child drivers.

## `sources/bpf-next/drivers/cache/Kconfig`
Purpose: Kconfig surface for cache-maintenance drivers split into DMA noncoherency support and memory-hotplug style cache flushing support.

Important symbols/configuration: top-level booleans `CACHEMAINT_FOR_DMA` and `CACHEMAINT_FOR_HOTPLUG`; selectable drivers are `AX45MP_L2_CACHE`, `SIFIVE_CCACHE`, `STARFIVE_STARLINK_CACHE`, and `HISI_SOC_HHA`. Several entries select RISC-V cache-maintenance support symbols such as `RISCV_NONSTANDARD_CACHE_OPS` and `RISCV_DMA_NONCOHERENT`.

Dependencies: architecture-gated. DMA support is RISC-V-only; `STARFIVE_STARLINK_CACHE` also requires `64BIT`; `HISI_SOC_HHA` is `(ARM64 && ACPI) || COMPILE_TEST` and depends on `GENERIC_CPU_CACHE_MAINTENANCE` via the hotplug menu.

Integration role: controls which source files in `drivers/cache/Makefile` build and which arch/framework hooks become active.

Risks: symbol selection matters semantically, not just for build. For example, selecting `RISCV_NONSTANDARD_CACHE_OPS` opts into software-managed cache ops paths; enabling `HISI_SOC_HHA` without the broader cache coherency framework would be invalid.

Study notes: this file is the dependency map for the cache drivers below. Read it together with `drivers/cache/Makefile` to see which objects are architecture- or feature-gated.

## `sources/bpf-next/drivers/cache/Makefile`
Purpose: build wiring for cache-maintenance drivers.

Important symbols/configuration: object mapping is direct: `ax45mp_cache.o`, `sifive_ccache.o`, `starfive_starlink_cache.o`, and `hisi_soc_hha.o` under their corresponding Kconfig symbols.

Dependencies: purely Kbuild-driven; no extra per-object flags or generated sources are declared here.

Integration role: connects the Kconfig symbols in `drivers/cache/Kconfig` to compilation/linking into the kernel or modules.

Risks: none in logic, but this is the single source of build inclusion for the cache directory.

Study notes: useful mainly as a manifest; behavior is entirely in the associated `.c` files.

## `sources/bpf-next/drivers/cache/ax45mp_cache.c`
Purpose: early-init RISC-V noncoherent DMA cache-maintenance support for Andes AX45MP L2 cache.

Important symbols/configuration: global `ax45mp_priv` stores L2 base and validated line size; cache ops are exposed through `ax45mp_cmo_ops`; hardware sequencing uses Andes CSRs `UCCTLBEGINADDR`/`UCCTLCOMMAND` for L1 and MMIO command/status registers for L2. DT compatible is `andestech,ax45mp-cache` and `cache-line-size` must equal `64`.

Dependencies: RISC-V nonstandard cache ops framework, DT resource lookup, `virt_to_phys()/phys_to_virt()`, and early init via `early_initcall()`.

Integration role: if no hardware CBOM interface exists (`riscv_cbom_block_size` nonzero case), the driver ioremaps the controller, validates the line size, and registers software cache ops for writeback/invalidate/writeback-invalidate used by noncoherent DMA paths.

Risks: global singleton design assumes one controller; maintenance converts physical DMA addresses back to kernel virtual addresses with `phys_to_virt()`, so it presumes direct mappings; L2 polling is busy-wait only; line size mismatch hard-fails setup. Returning success early when CBOM exists means the driver may map nothing and install no ops.

Study notes: `ax45mp_cpu_cache_operation()` is the real hardware algorithm. The DMA entry points only align ranges, disable local IRQs, and delegate to the per-line L1+L2 operation loop.

## `sources/bpf-next/drivers/cache/hisi_soc_hha.c`
Purpose: ACPI-discovered HiSilicon Hydra Home Agent driver implementing cache-maintenance operations for hotplug-like coherency flows through the generic cache coherency framework.

Important symbols/configuration: `struct hisi_soc_hha` embeds `struct cache_coherency_ops_inst` first, plus a mutex and MMIO base; ops are `hisi_soc_hha_wbinv()` and `hisi_soc_hha_done()`; maintenance operates on 128-byte granularity using `HISI_HHA_CTRL`, start, and length registers.

Dependencies: `linux/cache_coherency.h` framework, ACPI match `HISI0511`, platform resources/MMIO, and `readl_poll_timeout_atomic()` for completion detection.

Integration role: probe allocates and registers a cache coherency ops instance, mapping one HHA device. The framework can then dispatch writeback+invalidate requests to each registered instance and later call `.done()` to wait for completion.

Risks: the driver intentionally does no address-to-HHA filtering and relies on hardware to ignore irrelevant ranges; only `wbinv` is implemented; overlapping accesses are serialized per instance but not globally across multiple HHAs; zero-size requests are rejected. Completion timeout returns `-EBUSY` before submission or `-ETIMEDOUT` in `.done()`.

Study notes: the locking pattern is simple but important: submission and completion each take the same mutex, so callers must expect serialized asynchronous command usage. Range programming writes `size - 1` because hardware interprets the end as inclusive.

## `sources/bpf-next/drivers/cache/sifive_ccache.c`
Purpose: SiFive composable cache controller driver providing ECC interrupt handling, cache topology exposure, optional nonstandard RISC-V cache ops, and a debugfs ECC injection hook.

Important symbols/configuration: global `ccache_base`, `g_irq[]`, and `level`; DT match table includes SiFive, StarFive, and Eswin compatibles with quirk bits `QUIRK_NONSTANDARD_CACHE_OPS` and `QUIRK_BROKEN_DATA_UNCORR`; `ccache_mgmt_ops` maps all DMA cache ops to controller flush-by-physical-address; sysfs-private attribute `number_of_ways_enabled` is attached to the cacheinfo leaf at the configured `cache-level`.

Dependencies: RISC-V cacheinfo/noncoherent cache-op infrastructure, platform IRQs, OF address lookup, debugfs, and `soc/sifive/sifive_ccache.h` for notifier event types.

Integration role: `sifive_ccache_init()` runs at `arch_initcall()`, finds the controller node, ioremaps it, reads topology, optionally installs nonstandard cache ops and cacheinfo hooks, sets up debugfs, then registers a platform driver. The platform probe only wires ECC interrupts and reports/cascades errors through an atomic notifier chain.

Risks: strong reliance on global singleton state; init and probe are split, so MMIO is established before platform-driver binding; uncorrectable directory ECC triggers `panic()`, while data uncorrectable may be skipped for broken hardware; flush ops assume 64-byte lines and simply push aligned physical lines through FLUSH32/64 registers. The init path does not unregister anything on later failures beyond `iounmap()`.

Study notes: separate the two roles mentally: early architecture integration in `sifive_ccache_init()` and runtime IRQ/ECC service in `sifive_ccache_probe()/ccache_int_handler()`. The notifier chain is the extensibility point for external error consumers.

## `sources/bpf-next/drivers/cache/starfive_starlink_cache.c`
Purpose: early-init noncoherent DMA cache-maintenance support for StarFive StarLink cache controller.

Important symbols/configuration: global `starlink_cache_base`; register interface uses start/end address registers plus `STARLINK_CACHE_FLUSH_CTL`; supported operation modes are clean+invalidate, invalidate-only, and clean-shared; compatible is `starfive,jh8100-starlink-cache`; DT property `cache-block-size` must be aligned to `0x40`.

Dependencies: RISC-V noncoherent cache-op framework, OF MMIO mapping, 64-bit MMIO helpers, and atomic polling via `readq_poll_timeout_atomic()`.

Integration role: `starlink_cache_init()` reads DT block size, maps the controller, publishes `riscv_cbom_block_size`, marks noncoherent support, and registers range-based DMA cache ops. Each op writes `[paddr, paddr + size]` into hardware and polls for completion.

Risks: no explicit zero-length fast path; end-address semantics are delegated entirely to hardware and the code does not align the range itself; timeout is long (`5s`) and only emits a warning, not an error return. The implementation is singleton and early-init only.

Study notes: unlike `ax45mp_cache.c`, this driver does not walk cache lines in software; it delegates whole-range maintenance to hardware. The only validation at init is block-size alignment.

## `sources/bpf-next/drivers/cdrom/Makefile`
Purpose: Kbuild manifest for the CD-ROM subsystem objects in this directory.

Important symbols/configuration: `cdrom.o` builds under `CONFIG_CDROM`; `gdrom.o` builds under `CONFIG_GDROM`.

Dependencies: direct Kconfig-to-object mapping only.

Integration role: ensures the uniform CD-ROM layer is built independently from any optional low-level Dreamcast GD-ROM support.

Risks: none in behavior.

Study notes: this file mostly signals that `cdrom.c` is intended as shared infrastructure, not a hardware-specific driver.

## `sources/bpf-next/drivers/cdrom/cdrom.c`
Purpose: the uniform Linux CD-ROM core. It provides registration, open/release policy, media-change tracking, common ioctl handling, MMC packet-command helpers, DVD auth/structure access, MRW/DVD-RAM writeability handling, changer support, CDDA reading, and sysctl exposure.

Important symbols/configuration: central object is `struct cdrom_device_info` operated through `struct cdrom_device_ops`; `CDROM_CAN()` masks capability bits against driver-provided `cdi->mask`; module parameters/sysctl-backed defaults are `debug`, `autoclose`, `autoeject`, `lockdoor`, `check_media_type`, `mrw_format_restart`; exported APIs include `register_cdrom()`, `unregister_cdrom()`, `cdrom_open()`, `cdrom_release()`, `cdrom_ioctl()`, `cdrom_multisession()`, `cdrom_read_tocentry()`, `cdrom_mode_sense()`, `cdrom_mode_select()`, `cdrom_get_last_written()`, and `cdrom_probe_write_features()`.

Dependencies: block layer, SCSI/MMC packet-command definitions, `linux/cdrom.h`, usercopy helpers, sysctl/procfs, and low-level drivers supplying `cdrom_device_ops`. Generic MMC behavior relies heavily on `generic_packet()`.

Integration role: low-level CD drivers register `gendisk` + `cdrom_device_info`; this file then standardizes userspace-visible behavior and device policy. The ioctl path first handles generic uniform commands, then MMC packet-based commands when supported, and finally falls back to legacy audio ioctl hooks. It also propagates write-capability state into `set_disk_ro()` during registration.

Risks: very large, stateful legacy core with many policy branches. Concurrency is mixed: `cdrom_list` is mutex-protected, but media-change event buffering explicitly lacks proper locking. Many paths rely on low-level ops behaving consistently with advertised capabilities. Some flows retry with alternate MMC commands or block sizes, and errors are intentionally softened for compatibility. The MRW/DVD writeability logic is subtle and tied to feature probing order before `register_cdrom()`.

Study notes: start with lifecycle and dispatch: `register_cdrom()`, `cdrom_open()/cdrom_release()`, `cdrom_ioctl()`, then `mmc_ioctl()`. After that, read feature-specific helpers in clusters: MRW/DVD write handling, TOC/audio/CDDA helpers, changer support, and sysctl state propagation. The file is both policy engine and protocol adapter, so distinguish user-facing decisions from packet-command marshalling.
