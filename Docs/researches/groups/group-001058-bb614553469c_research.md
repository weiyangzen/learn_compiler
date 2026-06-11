## `sources/bpf-next/drivers/base/regmap/regmap.c`
- Purpose: core regmap implementation for register I/O abstraction, cache coordination, register formatting/parsing, locking, range paging, async writes, and field helpers.
- Important symbols/config: `__regmap_init()` builds `struct regmap` from `regmap_config`/`regmap_bus`; `regmap_write/read/raw/bulk/multi_reg_*`; `_regmap_update_bits()`; `regmap_field_*`; lock backends (`mutex`, `spinlock`, `raw_spinlock`, `hwspinlock`, no-lock); formatters/parsers for 8/16/24/32-bit and packed register/value layouts.
- Dependencies: Linux device model/devres, debugfs hooks, tracepoints from local `trace.h`, regcache API, rbtree for ranged window mappings, hwspinlock, firmware node property endianness, waitqueues/lists for async I/O.
- Integration role: this is the shared plumbing used by bus-specific and driver-specific regmaps; it mediates cache-vs-hardware behavior, register access policies (`writeable/readable/volatile/precious`), page selector windows, and optional async bus write support.
- Risks/study notes: behavior is highly config-driven and easy to misconfigure; several paths depend on exact `reg_bits/val_bits/endianness` combinations; cache semantics (`cache_only`, `cache_bypass`, `defer_caching`) materially change I/O; async writes require bus support and careful completion via `regmap_async_complete()`; range paging rejects writes crossing windows/pages and uses a second work buffer to avoid selector recursion.

## `sources/bpf-next/drivers/base/regmap/trace.h`
- Purpose: tracepoint definitions for regmap operations.
- Important symbols/config: event classes `regmap_reg`, `regmap_bulk`, `regmap_block`, `regmap_bool`, `regmap_async`; concrete events like `regmap_reg_write`, `regmap_hw_read_start/done`, `regcache_sync`, `regcache_drop_region`.
- Dependencies: kernel tracepoint infrastructure, `internal.h` for `regmap_name(map)`.
- Integration role: included with `CREATE_TRACE_POINTS` in `regmap.c`, giving observability for per-register, bulk, cache, and async flows without altering control logic.
- Risks/study notes: bulk events copy payload bytes into trace buffers, so large/verbose traces can be expensive; event payload shape is ABI-relevant for tracing users.

## `sources/bpf-next/drivers/base/soc.c`
- Purpose: generic SoC identification/registration support exposing machine/family/revision/serial/soc_id via sysfs and match helpers.
- Important symbols/config: `struct soc_device`, `soc_device_register()/unregister()`, `soc_device_match()`, `soc_attr_read_machine()`, `soc_bus_type`, global `early_soc_dev_attr`.
- Dependencies: device core, sysfs attribute groups, `ida` for unique `socN` names, OF helper `of_machine_read_model()`, glob matching for attribute-based lookup.
- Integration role: platform code registers a `soc_device_attribute`; consumers can later match against wildcarded SoC descriptors instead of DT compatibles.
- Risks/study notes: only one pre-bus-registration deferred `early_soc_dev_attr` is supported; visibility of sysfs files depends on non-NULL strings; unregister path clears the global early pointer, so ordering matters if early registration is used.

## `sources/bpf-next/drivers/base/swnode.c`
- Purpose: software-node backend for the firmware-node (`fwnode`) abstraction, including property storage, hierarchy, graph endpoints, and device attachment.
- Important symbols/config: `struct swnode`, `software_node_ops`, `property_entries_dup()/free()`, `software_node_register()/unregister()`, `fwnode_create_software_node()`, `device_add_software_node()`, `device_create_managed_software_node()`, `software_node_notify()`.
- Dependencies: kobject/kset lifetime management, `ida` for child IDs, property entry schema from `<linux/property.h>`, fwnode graph/reference APIs, sysfs links.
- Integration role: lets drivers/platform code synthesize firmware-style nodes and properties at runtime, so generic property and graph consumers work without DT/ACPI backing.
- Risks/study notes: node lookup is linear over the global kset list; property duplication is deep and type-sensitive, especially for string/ref properties; `software_node_notify()` takes an extra kobject ref before creating links and visible failure paths do not obviously drop it, so link-creation errors are worth scrutiny; `device_create_managed_software_node()` does not guard against an existing software node the way `device_add_software_node()` does.

## `sources/bpf-next/drivers/base/syscore.c`
- Purpose: registration and execution of system-core suspend/resume/shutdown callbacks.
- Important symbols/config: `register_syscore()`, `unregister_syscore()`, `syscore_suspend()`, `syscore_resume()`, `syscore_shutdown()`, global `syscore_list`.
- Dependencies: mutex/list primitives, PM sleep helpers, `trace_suspend_resume`.
- Integration role: late suspend/resume layer for code that must run with one CPU online and interrupts disabled, plus shutdown ordering.
- Risks/study notes: suspend callbacks execute in reverse registration order and resumes on failure continue from the failed point onward; shutdown is mutex-protected, but suspend/resume themselves rely on execution context guarantees rather than the mutex.

## `sources/bpf-next/drivers/base/test/Kconfig`
- Purpose: Kconfig entries for device-core/base KUnit and module tests.
- Important symbols/config: `TEST_ASYNC_DRIVER_PROBE`, `DM_KUNIT_TEST`, `DRIVER_PE_KUNIT_TEST`.
- Dependencies: `m` for the async probe module, `KUNIT` for test suites.
- Integration role: gates which base-driver tests build into the kernel or modules.
- Risks/study notes: `DM_KUNIT_TEST` and `DRIVER_PE_KUNIT_TEST` default on under `KUNIT_ALL_TESTS`, so broad test configs automatically pull them in.

## `sources/bpf-next/drivers/base/test/Makefile`
- Purpose: build rules for the base-driver tests.
- Important symbols/config: objects for `test_async_driver_probe.o`, `root-device-test.o`, `platform-device-test.o`, `property-entry-test.o`; special `CFLAGS_property-entry-test.o += $(DISABLE_STRUCTLEAK_PLUGIN)`.
- Dependencies: Kconfig symbols from the adjacent `Kconfig`.
- Integration role: maps test configs to kernel objects/modules.
- Risks/study notes: the structleak plugin is explicitly disabled for `property-entry-test`, indicating the test depends on exact property layout/initialization behavior.

## `sources/bpf-next/drivers/base/test/platform-device-test.c`
- Purpose: KUnit coverage for platform-device devm teardown behavior and null-node match helpers.
- Important symbols/config: `platform_device_devm_*` tests, `fake_driver`/`fake_probe`, `platform_device_find_by_null_test`, `RELEASE_TIMEOUT_MS`.
- Dependencies: platform bus/device APIs, devm actions, waitqueues, OF/bus match helpers, KUnit resource wrappers.
- Integration role: validates that managed actions run for both probed and unprobed platform devices, even when an extra device ref is held.
- Risks/study notes: tests are timeout-based and assume release/probe completes within 100 ms; they verify API behavior around NULL OF/fwnode/ACPI inputs, not hardware paths.

## `sources/bpf-next/drivers/base/test/property-entry-test.c`
- Purpose: KUnit tests for the property-entry API using software nodes as the backing fwnode implementation.
- Important symbols/config: tests for scalar and array numeric properties, string properties, booleans, inline-copy behavior, and reference properties (`PROPERTY_ENTRY_REF*`, `SOFTWARE_NODE_REFERENCE`).
- Dependencies: `fwnode_create_software_node()`, property/fwnode read helpers, software-node registration group APIs.
- Integration role: exercises the property-entry copy/read semantics that `swnode.c` implements and other property consumers depend on.
- Risks/study notes: tests intentionally validate cross-size counting behavior (for example counting a `u64` blob as `u16` elements); reference tests cover indexed and padded args but not malformed reference storage cases.

## `sources/bpf-next/drivers/base/test/root-device-test.c`
- Purpose: KUnit coverage for devm teardown on root devices (bus-less devices).
- Important symbols/config: `root_device_devm_*` tests, `devm_device_action`, `devm_put_device_action`, `RELEASE_TIMEOUT_MS`.
- Dependencies: root device registration APIs, devm actions, waitqueues, KUnit.
- Integration role: complements the platform-device tests by validating the same lifetime rules on devices without a bus/probe path.
- Risks/study notes: also timeout-driven; scope is limited to teardown and extra-reference behavior.

## `sources/bpf-next/drivers/base/test/test_async_driver_probe.c`
- Purpose: runtime test module for asynchronous vs synchronous driver probing behavior.
- Important symbols/config: `async_driver` with `PROBE_PREFER_ASYNCHRONOUS`, `sync_driver` with `PROBE_FORCE_SYNCHRONOUS`, `TEST_PROBE_DELAY`, `TEST_PROBE_THRESHOLD`, atomic counters for warnings/errors/timeouts/completions.
- Dependencies: platform bus, NUMA/topology helpers, `ktime`, module init/exit.
- Integration role: measures whether driver registration/device registration latency reflects expected async or sync probing semantics and records NUMA mismatches for async execution.
- Risks/study notes: this is timing-sensitive and sleeps for 5 seconds per probe, so it is environment-dependent rather than a deterministic unit test; failure cleanup and success criteria rely on all async probes finishing while sync cases are exercised.

## `sources/bpf-next/drivers/base/topology.c`
- Purpose: exports CPU topology and capacity information through sysfs.
- Important symbols/config: generated `*_show` and `*_read` helpers, `topology_attr_group`, CPU hotplug setup via `cpuhp_setup_state()`, per-CPU `cpu_scale`, `cpu_capacity` sysfs file.
- Dependencies: CPU topology APIs (`topology_*`), cpumask alloc/print helpers, CPU hotplug state machine, device/sysfs core.
- Integration role: adds `/sys/devices/system/cpu/cpu*/topology/*` binary/text attributes and a separate `cpu_capacity` attribute for scheduler capacity.
- Risks/study notes: feature visibility is compile-time conditional (`TOPOLOGY_*_SYSFS`); `cpu_capacity_sysctl_add()` ignores `device_create_file()` failure and still returns 0, so sysfs creation problems are not surfaced.

## `sources/bpf-next/drivers/base/trace.c`
- Purpose: tracepoint instantiation unit for device-core trace events.
- Important symbols/config: only `#define CREATE_TRACE_POINTS` and inclusion of local `trace.h`.
- Dependencies: paired with `drivers/base/trace.h`.
- Integration role: produces the actual tracepoint definitions for the device-core devres event class.
- Risks/study notes: no logic here; all semantics live in the header definitions.

## `sources/bpf-next/drivers/base/trace.h`
- Purpose: device-core tracepoint definitions, currently focused on devres logging.
- Important symbols/config: `DECLARE_EVENT_CLASS(devres)`, concrete `devres_log` event with device name, operation string, node pointer, resource name, and size.
- Dependencies: `<linux/device.h>`, tracepoint infrastructure.
- Integration role: gives the base device core a stable trace surface for resource-management operations.
- Risks/study notes: the trace payload includes raw pointers and names, so it is useful for debugging internals but exposes low-level implementation detail to tracing users.

## `sources/bpf-next/drivers/base/transport_class.c`
- Purpose: generic transport-class infrastructure built on attribute containers.
- Important symbols/config: `transport_class_register()/unregister()`, `anon_transport_class_register()/unregister()`, `transport_setup/add/configure/remove/destroy_device()`, helper callbacks around `attribute_container_*`.
- Dependencies: class subsystem, attribute-container framework, optional statistics/encryption sysfs groups.
- Integration role: lets HBAs or similar controller subsystems attach transport-specific class devices and sysfs attributes to generic devices without hardwiring that logic into the core command layer.
- Risks/study notes: lifecycle is split across setup/add/configure/remove/destroy, so callers must preserve ordering; anonymous transport classes use a dummy callback sentinel to suppress class-device teardown behavior, which is subtle but intentional.

## `sources/bpf-next/drivers/bcma/Kconfig`
- Purpose: BCMA bus-driver configuration matrix.
- Important symbols/config: top-level `BCMA`, host backends (`BCMA_HOST_PCI`, `BCMA_HOST_SOC`), optional core drivers (`BCMA_DRIVER_PCI`, `BCMA_DRIVER_MIPS`, `BCMA_DRIVER_GMAC_CMN`, `BCMA_DRIVER_GPIO`), flash helpers (`BCMA_PFLASH`, `BCMA_SFLASH`, `BCMA_NFLASH`), debug flag.
- Dependencies: PCI, MIPS, GPIOLIB, `HAS_IOMEM`, `HAS_DMA`, `PCI_DRIVERS_LEGACY`, `OF` indirectly through code.
- Integration role: selects which BCMA bus environments and per-core support code build.
- Risks/study notes: several symbols default `y`, so enabling `BCMA` pulls in substantial support automatically; some options are only valid built-in (`BCMA_DRIVER_PCI_HOSTMODE` depends on `BCMA = y`).

## `sources/bpf-next/drivers/bcma/Makefile`
- Purpose: object composition for the BCMA subsystem.
- Important symbols/config: always-built core objects (`main.o`, `scan.o`, `core.o`, `sprom.o`, chipcommon drivers) plus conditional per-feature objects.
- Dependencies: the BCMA Kconfig symbols.
- Integration role: assembles `bcma.o` from bus core, host backends, and optional device/core support.
- Risks/study notes: `CONFIG_BCMA_DEBUG` maps to `-DDEBUG`, so debug logging is compile-time enabled across the subsystem.

## `sources/bpf-next/drivers/bcma/bcma_private.h`
- Purpose: private BCMA subsystem header for internal prototypes, logging helpers, and config-based stubs.
- Important symbols/config: `bcma_err/warn/info/debug` macros, internal function declarations for bus/core/chipcommon/PMU/host/gpio/MIPS support, many `#ifdef CONFIG_*` inline fallbacks.
- Dependencies: public `<linux/bcma/bcma.h>`, delay helpers, platform-device declarations for flash devices.
- Integration role: centralizes cross-file wiring for the BCMA implementation and hides absent-feature behavior behind stubs.
- Risks/study notes: some unsupported-feature stubs log and return success-like values (`0`) rather than hard failure, so callers must know whether “not supported” is fatal.

## `sources/bpf-next/drivers/bcma/core.c`
- Purpose: low-level BCMA core control operations.
- Important symbols/config: `bcma_core_is_enabled()`, `bcma_core_disable()`, `bcma_core_enable()`, `bcma_core_set_clockmode()`, `bcma_core_pll_ctl()`, `bcma_core_dma_translation()`, local polling helper `bcma_core_wait_value()`.
- Dependencies: BCMA MMIO accessors/constants, jiffies/delay helpers.
- Integration role: shared primitive layer for reset, clock, PLL-resource, and DMA-mode handling used by higher-level BCMA core drivers.
- Risks/study notes: several operations only warn on timeout and still continue; `bcma_core_enable()` always returns 0; DMA translation falls back to `BCMA_DMA_TRANSLATION_NONE` after logging an unknown host type.

## `sources/bpf-next/drivers/bcma/driver_chipcommon.c`
- Purpose: driver for the BCMA ChipCommon core, covering PMU hookup, flash detection, watchdog setup, GPIO register access, and serial-port discovery.
- Important symbols/config: `bcma_core_chipcommon_early_init()/init()`, `bcma_chipco_watchdog_*`, `bcma_core_chipcommon_flash_detect()`, GPIO helpers (`*_gpio_*`), `bcma_chipco_serial_init()`.
- Dependencies: BCMA PMU/chipcommon register helpers, platform device registration for watchdog/flash child devices, optional MIPS support.
- Integration role: central SoC-management block for BCMA buses; initializes clocks/resources early, detects boot flash attachment, exposes watchdog and GPIO capabilities, and configures UART metadata.
- Risks/study notes: heavy chip/revision-specific branching and hardcoded magic values; flash detection only runs for `BCMA_HOSTTYPE_SOC`; unsupported power-control capability is logged but not implemented; watchdog behavior diverges between PMU-backed and legacy ChipCommon timers.

## `sources/bpf-next/drivers/bcma/driver_chipcommon_b.c`
- Purpose: support for the “ChipCommon B” unit, mainly MII management register access.
- Important symbols/config: `bcma_chipco_b_mii_write()`, `bcma_core_chipcommon_b_init()`, `bcma_core_chipcommon_b_free()`, local `bcma_wait_reg()`.
- Dependencies: `ioremap/iounmap`, raw MMIO readl/writel, BCMA address constants.
- Integration role: optional side-unit initialization that maps a second address space and provides an MII write path.
- Risks/study notes: `bcma_core_chipcommon_b_init()` sets `setup_done` before `ioremap()` succeeds, so an `-ENOMEM` failure leaves the instance marked initialized with `mii == NULL`, which is a visible reinit hazard.

## `sources/bpf-next/drivers/bcma/driver_chipcommon_nflash.c`
- Purpose: initialize BCMA ChipCommon NAND-flash metadata and prepare a NAND platform device.
- Important symbols/config: global `bcma_nflash_dev`, alternate name `bcma_brcmnand`, `bcma_nflash_init()`, `probes[] = { "bcm47xxpart", NULL }`.
- Dependencies: ChipCommon capability/status bits, `brcmnand` platform data, platform-device infrastructure.
- Integration role: identifies supported NAND-boot configurations and fills `cc->nflash` plus platform-device state for later registration.
- Risks/study notes: uses a mutable global `platform_device` and mutates its `.name`/`.dev.platform_data`, so multiple BCMA instances would share that state; support is restricted to specific chip/revision combinations.

## `sources/bpf-next/drivers/bcma/driver_chipcommon_pflash.c`
- Purpose: initialize metadata for ChipCommon-attached parallel flash.
- Important symbols/config: global `bcma_pflash_dev`, static `physmap_flash_data` and `resource`, `bcma_pflash_init()`.
- Dependencies: MTD physmap platform data, BCMA flash config registers/constants.
- Integration role: determines bus width and physical resource range so the generic physmap-flash driver can later bind.
- Risks/study notes: resource/data are global mutable objects, so the setup is effectively singleton-style rather than per-bus-instance.

## `sources/bpf-next/drivers/bcma/driver_chipcommon_pmu.c`
- Purpose: BCMA PMU and PLL programming layer.
- Important symbols/config: PMU register helpers (`bcma_chipco_pll_*`, `*_maskset`), `bcma_pmu_early_init()/init()`, clock queries (`bcma_pmu_get_alp_clock()`, `bcma_pmu_get_bus_clock()`, `bcma_pmu_get_cpu_clock()`), resource-mask setup, chip-specific workarounds, `bcma_pmu_spuravoid_pllupdate()`.
- Dependencies: ChipCommon PMU register space, chip ID/package/revision decoding, delay/polling helpers, bus/core topology.
- Integration role: provides clock-frequency discovery and chip bring-up programming that higher BCMA code depends on for watchdog timing, CPU/bus clock reporting, and RF/PLL tuning.
- Risks/study notes: implementation is dominated by chip-specific magic constants and fallback defaults; unsupported chip IDs often degrade to warnings plus generic clocks; `spuravoid` handling indexes chip-specific tables directly, so valid caller-supplied modes are assumed rather than validated here.

## `sources/bpf-next/drivers/bcma/driver_chipcommon_sflash.c`
- Purpose: detect and describe ChipCommon-attached serial flash devices.
- Important symbols/config: global `bcma_sflash_dev` and resource, device tables for ST/SST/Atmel parts, `bcma_sflash_cmd()`, `bcma_sflash_init()`.
- Dependencies: ChipCommon flash control/data/address registers, platform-device infrastructure.
- Integration role: probes the flash ID over ChipCommon’s flash interface, fills size/block geometry into `cc->sflash`, and prepares a child platform device for later registration.
- Risks/study notes: mutable global platform-device/resource state again implies singleton assumptions; busy-wait command completion uses a fixed 1000-iteration loop and only logs on timeout; unsupported vendor/ID combinations return `-ENOTSUPP`.

## `sources/bpf-next/drivers/bcma/driver_gmac_cmn.c`
- Purpose: minimal initializer for the BCMA GBIT MAC COMMON core wrapper.
- Important symbols/config: `bcma_core_gmac_cmn_init()` initializes `phy_mutex`.
- Dependencies: BCMA gmac-common driver struct definition.
- Integration role: establishes basic synchronization state for later PHY/GMAC operations implemented elsewhere.
- Risks/study notes: no hardware programming is visible here; this file is purely structural initialization.

## `sources/bpf-next/drivers/bcma/driver_gpio.c`
- Purpose: GPIO controller and optional IRQ support for BCMA ChipCommon GPIOs.
- Important symbols/config: gpio-chip callbacks (`get/set/direction_*`, `request/free`), optional IRQ chip/handler under built-in BCM47XX/BCM_5301X configs, `bcma_gpio_init()/unregister()`.
- Dependencies: gpiolib, IRQ core, BCMA ChipCommon GPIO register helpers, firmware-node exposure via `dev_fwnode(&cc->core->dev)`.
- Integration role: registers the ChipCommon GPIO block as a Linux GPIO controller and, on SoC builds, maps the parent BCMA IRQ to per-GPIO interrupts.
- Risks/study notes: IRQ support is compile-time and topology-dependent; `request()` unconditionally forces ChipCommon ownership, clears pulldown, and enables pullup, so policy is baked into the driver; GPIO numbering is absolute for some built-in/SoC cases and dynamic otherwise.

## `sources/bpf-next/drivers/bcma/driver_mips.c`
- Purpose: BCMA MIPS74K core support for IRQ routing, boot-device detection, NVRAM source selection, serial early init, and chip-specific interrupt quirks.
- Important symbols/config: `bcma_core_mips_irq()/set_irq()`, `bcma_core_mips_early_init()/init()`, `bcma_cpu_clock()`, boot-device enum and detection helpers, quirk helpers for BCM47162A0 and BCM5357B0.
- Dependencies: BCMA core/chipcommon/PMU helpers, optional BCM47XX NVRAM init, serial register metadata, per-core lookup APIs.
- Integration role: this is the SoC-side policy layer that maps BCMA cores onto CPU interrupt lines and initializes early MIPS-platform services.
- Risks/study notes: IRQ routing is highly chip-specific and uses hardcoded assignments; unknown chips fall back to generic `bcma_core_irq(core, 0)` plus an error log; recursive IRQ reassignment in `bcma_core_mips_set_irq()` can move an existing user to IRQ0 to free a line, which is subtle but intentional.
