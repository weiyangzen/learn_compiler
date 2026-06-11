## `sources/bpf-next/drivers/misc/ibmvmc.c`
- Purpose: IBM Power virtual management channel driver exposing a misc char device (`ibmvmc`) and a VIO-backed CRQ/RDMA transport to PHYP/HMC.
- Important symbols:
  - Global singleton state: `ibmvmc`, `hmcs[]`, `ibmvmc_adapter`.
  - Hypervisor calls: `h_copy_rdma()`, `h_free_crq()`, `h_request_vmc()`.
  - CRQ lifecycle: `ibmvmc_init_crq_queue()`, `ibmvmc_reset_crq_queue()`, `ibmvmc_release_crq_queue()`, `ibmvmc_task()`.
  - User API: `ibmvmc_open/read/write/poll/ioctl`, with ioctls `VMC_IOCTL_SETHMCID`, `VMC_IOCTL_QUERY`, `VMC_IOCTL_REQUESTVMC`.
  - Session/buffer flow: `ibmvmc_setup_hmc()`, `ibmvmc_send_open()`, `ibmvmc_send_msg()`, `ibmvmc_recv_msg()`, `ibmvmc_return_hmc()`.
- Dependencies/integration:
  - Depends on PowerPC VIO and PLPAR hypervisor interfaces (`plpar_hcall*`, `H_*`, `vio_*`).
  - Uses definitions from `ibmvmc.h` for CRQ layouts, state machines, buffer/session structs, and ioctl/message constants.
  - Registers both a misc device for user space and a `vio_driver` for the underlying transport.
- Risks:
  - Heavy reliance on global singleton state means only one adapter/driver instance is effectively modeled.
  - Concurrency is subtle: buffer ownership/free state is shared across tasklet, reset kthread, IRQ, and file ops; correctness depends on disciplined locking and DMA barriers.
  - Some helper paths scan or mutate buffer state with limited locking coverage, so this code is sensitive to races and reset timing.
  - Reset logic intentionally tears down all HMC sessions on transport faults; user-visible `-EIO/-EBUSY/-EBADFD` behavior can appear during partner resets.
- Study notes:
  - Read the code as two layered state machines: driver-wide CRQ init/capabilities/reset, then per-HMC open/ready/close.
  - Buffer direction/ownership matters: `VMC_BUF_OWNER_ALPHA` means local partition can use it; `VMC_BUF_OWNER_HV` means hypervisor owns it.
  - The critical transport pattern is RDMA first, then CRQ signal.

## `sources/bpf-next/drivers/misc/ibmvmc.h`
- Purpose: shared protocol/header definitions for the IBM VMC driver.
- Important symbols:
  - Limits/defaults: `MIN/MAX_*`, `DEFAULT_*`, `HMC_ID_LEN`.
  - UAPI-ish pieces: ioctl numbers `VMC_IOCTL_*`, `ibmvmc_query_struct`.
  - Wire protocol enums/constants: `VMC_MSG_*`, status codes, buffer ownership.
  - State enums: `enum ibmvmc_states`, `enum ibmhmc_states`.
  - Core structs: `ibmvmc_buffer`, `ibmvmc_admin_crq_msg`, `ibmvmc_crq_msg`, `crq_queue`, `crq_server_adapter`, `ibmvmc_hmc`, `ibmvmc_file_session`.
- Dependencies/integration:
  - Pulls in Linux types and VIO support.
  - Encodes CRQ message layout including big-endian fields used directly by hypervisor transport code.
- Risks:
  - Struct layout is protocol-critical; field order/endianness changes would break CRQ interoperability.
  - `ibmvmc_hmc` embeds fixed-size buffer arrays, so negotiated runtime limits must stay within these compile-time maxima.
- Study notes:
  - This file is the contract between file ops, CRQ processing, and hypervisor-facing packet formatting.
  - `ibmvmc_query_struct` is the only clearly user-consumed structure visible here.

## `sources/bpf-next/drivers/misc/ics932s401.c`
- Purpose: I2C hwmon-style driver exporting read-only clock/spread information from the ICS932S401 clock generator via sysfs.
- Important symbols:
  - Register map macros for vendor/device/revision, M/N divisors, spread, selector bits.
  - Cache container `struct ics932s401_data` with `regs[]`, `lock`, and refresh timestamp.
  - Refresh path: `ics932s401_update_device()`.
  - Frequency helpers: `calculate_cpu_freq()`, `calculate_src_freq()`, `calculate_pci_freq()`.
  - Sysfs attributes such as `cpu_clock`, `*_clock_selection`, `spread_enabled`, `cpu_spread`, `src_spread`.
- Dependencies/integration:
  - Pure I2C SMBus client driver with `.detect` scanning address `0x69`.
  - Uses a custom sysfs group rather than the hwmon subsystem.
- Risks:
  - Register reads silently coerce negative SMBus errors to `0`, so sysfs output can mask bus failures as bogus frequencies.
  - Detection and refresh assume the device requires 16-bit reads shifted by 8; that behavior is device-specific and central to correctness.
- Study notes:
  - Frequency reporting is derived, not directly read: M/N registers plus divisor lookup tables drive most attributes.
  - `show_value()` hardcodes USB and reference clocks; only CPU/SRC/PCI values are actually computed from device state.

## `sources/bpf-next/drivers/misc/isl29003.c`
- Purpose: I2C ambient light sensor driver for ISL29003 exposing configurable sysfs attributes and lux readings.
- Important symbols:
  - Register/bit definitions for command, control, range, resolution, mode, and power.
  - Cache layer: `struct isl29003_data` with `reg_cache[]` and mutex.
  - Cached register helpers: `__isl29003_read_reg()`, `__isl29003_write_reg()`.
  - User-visible sysfs: `range`, `resolution`, `mode`, `power_state`, `lux`.
  - PM hooks: suspend/resume preserve and restore cached register state.
- Dependencies/integration:
  - I2C SMBus byte transactions only.
  - Initializes by reading the first four registers and then writing default range/resolution/mode/power values.
- Risks:
  - `__isl29003_read_reg()` trusts the cache only; if hardware changes behind the driver, sysfs state can drift from reality.
  - `isl29003_init_client()` ignores return codes from default-setting writes, so probe success does not strictly guarantee all defaults were applied.
- Study notes:
  - Lux is computed from raw ADC plus configured gain/range and bit depth.
  - This is a small legacy sysfs driver, not an IIO/hwmon conversion.

## `sources/bpf-next/drivers/misc/isl29020.c`
- Purpose: simple I2C ALS driver for ISL29020 exporting sensor range and lux via sysfs.
- Important symbols:
  - Sysfs handlers: `als_sensing_range_show/store()` and `als_lux_input_data_show()`.
  - Power helpers: `als_set_power_state()`, `als_set_default_config()`.
  - Runtime PM hooks toggle bit 7 of register `0x00`.
- Dependencies/integration:
  - I2C SMBus byte transactions; runtime PM is used to power the sensor around lux reads.
  - Creates a sysfs subdirectory/group named `isl29020`.
- Risks:
  - Uses a global `DEFINE_MUTEX(mutex)` rather than per-device state, so multiple devices would serialize unnecessarily.
  - Probe has no per-device allocation/state object; the implementation is effectively singleton-style.
  - Lux path sleeps 100 ms on every read and does not balance `pm_runtime_get_sync()` failures explicitly.
- Study notes:
  - Range encoding is logarithmic (`1000/4000/16000/64000`) and written into the low two bits of register `0x00`.
  - Output lux is derived from the 16-bit sample and currently selected range.

## `sources/bpf-next/drivers/misc/keba/Kconfig`
- Purpose: Kconfig entrypoints for KEBA CP500 FPGA support and the LAN9252 configuration helper.
- Important symbols/configuration:
  - `CONFIG_KEBA_CP500`: PCI + I2C dependent, selects `AUXILIARY_BUS`.
  - `CONFIG_KEBA_LAN9252`: SPI dependent and gated on `KEBA_CP500 || COMPILE_TEST`.
- Dependencies/integration:
  - `KEBA_CP500` is the parent feature that discovers/registers FPGA subdevices.
  - `KEBA_LAN9252` is a separate SPI driver used by the CP500 stack.
- Risks:
  - `LAN9252` depends on the CP500 flow for practical deployment, but can be compile-tested separately.
- Study notes:
  - Module names are documented here: `cp500` and `lan9252`.

## `sources/bpf-next/drivers/misc/keba/Makefile`
- Purpose: build wiring for KEBA misc drivers.
- Important symbols/configuration:
  - `obj-$(CONFIG_KEBA_CP500) += cp500.o`
  - `obj-$(CONFIG_KEBA_LAN9252) += lan9252.o`
- Dependencies/integration:
  - Straight mapping from Kconfig symbols to object files.
- Risks:
  - None in logic; only build selection.
- Study notes:
  - Confirms the KEBA support is split into two independently compiled modules.

## `sources/bpf-next/drivers/misc/keba/cp500.c`
- Purpose: PCI driver for KEBA CP500-family system FPGA; discovers FPGA-contained functions and publishes them as auxiliary devices, plus exposes EEPROM slices and basic sysfs controls.
- Important symbols:
  - Device-family tables: `cp035_devices`, `cp505_devices`, `cp520_devices`.
  - Main state: `struct cp500`.
  - Auxiliary registration helpers: `cp500_register_i2c/spi/fan/batt/uart()`.
  - NVMEM split logic: `cp500_nvmem_register()`, notifier callback `cp500_nvmem()`.
  - Sysfs: `version` and `keep_cfg`.
  - PCI bring-up: `cp500_probe()`, IRQ setup via `cp500_enable()`.
- Dependencies/integration:
  - PCI parent owns BARs, MSI-X vectors, and a startup register window.
  - Publishes child devices over the auxiliary bus using types from `<linux/misc/keba.h>`.
  - Consumes I2C EEPROM/NVMEM registration to decide later SPI child population and to expose `cpu_eeprom` / `user_eeprom`.
- Risks:
  - Child registration is partially asynchronous: SPI registration depends on an NVMEM notifier firing for the CPU EEPROM.
  - `cp500_spi_info` is global mutable state; changing `platform_data` for one probe affects all instances.
  - Cleanup ordering matters because split NVMEM devices reference a shared underlying EEPROM handle.
- Study notes:
  - This is an aggregator/bridge driver more than a functional endpoint driver.
  - Hardware topology is encoded mostly in static offset tables and board-specific EEPROM semantics.

## `sources/bpf-next/drivers/misc/keba/lan9252.c`
- Purpose: SPI-based configuration helper for the LAN9252 EtherCAT slave controller used on KEBA CP500 systems.
- Important symbols:
  - SPI framing helpers: `lan9252_spi_read()`, `lan9252_spi_write()`.
  - CSR/MII access stack: `lan9252_esc_read/write()`, `lan9252_mii_read/write()`, wait helpers.
  - Probe sequence: `lan9252_init()`, `lan9252_access_mii()`, BMCR check/update in `lan9252_probe()`.
- Dependencies/integration:
  - Simple SPI driver matched as `"lan9252"`, typically instantiated by the CP500 SPI auxiliary path.
  - Uses standard MII register definitions from `<linux/mii.h>`.
- Risks:
  - Probe mutates PHY configuration unconditionally toward fixed 100 Mbps full duplex with autoneg disabled.
  - Retry/wait windows are tight and fixed in microseconds; slow hardware or timing variance could make bring-up fragile.
  - Endianness/packing of SPI command structs is protocol-critical.
- Study notes:
  - This driver is not a full network/EtherCAT stack; it is a configuration shim run at probe time.
  - Most logic is about tunneling ESC CSR/MII transactions over LAN9252 SPI registers.

## `sources/bpf-next/drivers/misc/kgdbts.c`
- Purpose: in-kernel KGDB test suite that acts as a fake KGDB I/O backend and script runner for breakpoint, single-step, bad-memory, NMI, and concurrency tests.
- Important symbols:
  - Transport emulation: `kgdbts_io_ops`, `kgdbts_get_char()`, `kgdbts_put_char()`.
  - Test scripting types: `struct test_struct`, `struct test_state`, arrays like `sw_breakpoint_test`, `sys_open_test`.
  - Packet machinery: `fill_get_buf()`, `validate_simple_test()`, `run_simple_test()`.
  - Core runners: `run_breakpoint_test()`, `run_singlestep_break_test()`, `run_kernel_clone_test()`, `kgdbts_run_tests()`.
  - Boot/runtime configuration: module param `kgdbts`, `__setup("kgdbts="...)`.
- Dependencies/integration:
  - Hooks into KGDB via `kgdb_register_io_module()`.
  - Uses kallsyms lookup to resolve symbol addresses and GDB packet formats to script debugger interactions.
- Risks:
  - Highly stateful global test machinery; not re-entrant and not safe for concurrent invocations.
  - Many tests intentionally crash, hang, or stall CPUs; this is destructive validation code, not ordinary diagnostics.
  - Behavior depends on arch-specific KGDB semantics, breakpoint sizes, and single-step emulation needs.
- Study notes:
  - The file is best read as a tiny state machine interpreter for expected GDB remote protocol exchanges.
  - Optional `F`, `S`, `N`, `I`, `V1`, `V2` config parsing controls which scripted scenarios run.

## `sources/bpf-next/drivers/misc/lan966x_pci.c`
- Purpose: PCI wrapper for Microchip LAN966x that creates a one-IRQ domain, loads an embedded DT overlay, and populates platform devices from that overlay.
- Important symbols:
  - Interrupt controller object: `struct pci_dev_intr_ctrl`.
  - IRQ plumbing: `pci_dev_create_intr_ctrl()`, `pci_dev_irq_handler()`, `pci_dev_irq_domain_ops`.
  - Overlay handling: `lan966x_pci_load_overlay()`, `lan966x_pci_unload_overlay()`.
  - Probe path: `lan966x_pci_probe()` validates `of_node`, enables PCI, sets up IRQ control, applies DT overlay, then `of_platform_default_populate()`.
- Dependencies/integration:
  - Requires dynamically created OF nodes for PCI devices (`CONFIG_PCI_DYNAMIC_OF_NODES` context).
  - Consumes embedded `__dtbo_lan966x_pci_*` symbols produced by the build.
  - Child devices come entirely from the overlay-driven platform population.
- Risks:
  - Driver hard-fails if no usable `of_node` exists, even if PCI enumeration succeeded.
  - IRQ domain only maps a single hardware interrupt (`hw=0`), so overlay children must fit that model.
  - Cleanup relies on overlay removal and platform depopulation staying aligned.
- Study notes:
  - This file is a PCI-to-device-tree bridge, not a functional LAN966x datapath implementation.
  - The DT overlay is central; without it, there are no populated child devices.

## `sources/bpf-next/drivers/misc/lattice-ecp3-config.c`
- Purpose: SPI FPGA configuration loader for Lattice ECP3 devices using a firmware blob (`lattice-ecp3.bit`).
- Important symbols:
  - Firmware async callback: `firmware_load()`.
  - FPGA command/status constants: `FPGA_CMD_*`, `FPGA_STATUS_*`, supported JEDEC IDs.
  - Probe/remove: `lattice_ecp3_probe()` requests firmware asynchronously; `remove()` waits for completion.
- Dependencies/integration:
  - SPI transport plus Linux firmware loader (`request_firmware_nowait()`).
  - Matches SPI IDs `ecp3-17` and `ecp3-35`.
- Risks:
  - Async firmware path performs many SPI operations without checking every return value; error propagation is inconsistent.
  - `release_firmware(fw)` is only called on the success path after size validation; early exits before that leak the firmware reference.
  - Configuration logic allocates a full `fw->size + 8` buffer, so large bitstreams depend on contiguous allocation.
- Study notes:
  - Sequence is: read ID/status, `REFRESH`, `WRITE_EN`, `CLEAR`, poll for cleared state, stream bitstream with `WRITE_INC`, `WRITE_DIS`, then re-read status.
  - Status/JEDEC are handled as big-endian 32-bit values.

## `sources/bpf-next/drivers/misc/lis3lv02d/Kconfig`
- Purpose: Kconfig for LIS3LV02D-family accelerometer support over SPI and I2C.
- Important symbols/configuration:
  - `CONFIG_SENSORS_LIS3_SPI`: depends on `!ACPI && SPI_MASTER && INPUT`, selects shared core.
  - `CONFIG_SENSORS_LIS3_I2C`: depends on `I2C && INPUT`, selects shared core.
- Dependencies/integration:
  - Both transport drivers depend on the common `SENSORS_LIS3LV02D` core.
- Risks:
  - SPI path explicitly excludes ACPI, reflecting transport/platform assumptions in the implementation.
- Study notes:
  - Help text documents both sysfs exposure and joystick/input-device behavior.

## `sources/bpf-next/drivers/misc/lis3lv02d/Makefile`
- Purpose: build rules for LIS3LV02D core and transport drivers.
- Important symbols/configuration:
  - Core: `lis3lv02d.o`
  - SPI glue: `lis3lv02d_spi.o`
  - I2C glue: `lis3lv02d_i2c.o`
- Dependencies/integration:
  - Standard split between shared core and per-bus frontends.
- Risks:
  - None beyond configuration/build selection.
- Study notes:
  - Confirms the design: one shared logic file with thin transport adapters.

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.c`
- Purpose: shared core for several ST accelerometers, covering chip identification, data conversion, sysfs, misc free-fall interface, input joystick support, IRQ handling, self-test, and power management helpers.
- Important symbols:
  - Global singleton device: `struct lis3lv02d lis3_dev`.
  - Data-path helpers: `lis3lv02d_get_xyz()`, `lis3lv02d_get_axis()`, chip-specific `read_data` implementations.
  - Power/context: `lis3lv02d_poweron()`, `lis3lv02d_poweroff()`, `lis3_context_save/restore()`.
  - Input/misc interfaces: `lis3lv02d_joystick_enable()`, `lis3lv02d_misc_*`.
  - Setup: `lis3lv02d_init_device()`, DT parser `lis3lv02d_init_dt()`, self-test `lis3lv02d_selftest()`.
- Dependencies/integration:
  - Bus frontends must fill function pointers (`read`, `write`, `blkread`, `init`, `reg_ctrl`) and set IRQ/platform data.
  - Uses faux devices for sysfs exposure, input subsystem for joystick, miscdevice for `/dev/freefall`, and optional runtime PM.
- Risks:
  - Global `lis3_dev` means the core is effectively singleton-oriented; multiple instances are awkward or unsafe.
  - Behavior varies significantly by `whoami`; correctness depends on picking the right register semantics, scale, and ODR masks.
  - IRQ and self-test handling for 8-bit variants is complex and platform-data driven.
- Study notes:
  - Read this as a chip-family framework with runtime-selected per-variant tables instead of separate drivers.
  - Three public faces exist: sysfs faux device, input joystick, and free-fall misc device.

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d.h`
- Purpose: internal header for the LIS3LV02D family core and bus glue.
- Important symbols:
  - Register enums for common, 8-bit, 12-bit, 3DC, and 331DLH variants.
  - Bitfield enums for control/status/wakeup/click configuration.
  - Device identity enums `WAI_*` and type enums.
  - Main core struct `struct lis3lv02d` with bus ops, caches, PM/input/misc state, IRQ config, platform data, and DT node.
  - Exported core API: `lis3lv02d_init_device()`, `lis3lv02d_poweron/off()`, `lis3lv02d_remove_fs()`, etc.
- Dependencies/integration:
  - Includes public platform-data definitions from `<linux/lis3lv02d.h>`.
  - Shared by both I2C and SPI transport files.
- Risks:
  - The struct mixes transport, PM, input, IRQ, and user-interface state, so lifecycle ordering is delicate.
  - Global `extern struct lis3lv02d lis3_dev` reinforces singleton assumptions.
- Study notes:
  - This file is the best map of chip capability differences and the core/bus contract.

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_i2c.c`
- Purpose: I2C transport layer for the LIS3LV02D core, adding regulator control, optional block reads, OF parsing, and PM hooks.
- Important symbols:
  - Regulator helper `lis3_reg_ctrl()`.
  - Bus ops: `lis3_i2c_read()`, `lis3_i2c_write()`, `lis3_i2c_blockread()`, `lis3_i2c_init()`.
  - Probe/remove and PM: `lis3lv02d_i2c_probe()`, `lis3lv02d_i2c_remove()`, runtime/system suspend helpers.
- Dependencies/integration:
  - Populates the global `lis3_dev` core object and then calls `lis3lv02d_init_device()`.
  - Uses optional DT bindings and platform data to configure axis mapping, interrupts, and block-read support.
- Risks:
  - Shares the global `lis3_dev`; multiple I2C devices are not cleanly modeled.
  - `lis3_i2c_read()` ignores SMBus error returns and always returns `0` after assigning the byte, which can hide bus faults.
  - Probe powers the device on twice conceptually: explicit regulator enable plus core init path.
- Study notes:
  - This is a relatively thin glue file; the important behavior is what it wires into `lis3_dev`.
  - Runtime PM simply maps to core `poweron/poweroff`.

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_spi.c`
- Purpose: SPI transport layer for the LIS3LV02D core.
- Important symbols:
  - Bus ops: `lis3_spi_read()`, `lis3_spi_write()`, `lis3_spi_init()`.
  - Probe/remove and simple system PM: `lis302dl_spi_probe()`, `lis302dl_spi_remove()`, suspend/resume helpers.
- Dependencies/integration:
  - Also reuses the global `lis3_dev` core object and invokes `lis3lv02d_init_device()`.
  - Optional OF parsing for `"st,lis302dl-spi"`.
- Risks:
  - Same singleton limitation as the I2C frontend.
  - SPI init always sets `CTRL1_PD0|Xen|Yen|Zen`, which is correct for classic variants but less parameterized than the I2C path.
  - No runtime PM integration here; only system sleep callbacks.
- Study notes:
  - The transport code is intentionally minimal; nearly all functionality lives in the shared core.

## `sources/bpf-next/drivers/misc/lkdtm/Makefile`
- Purpose: build composition for LKDTM (Linux Kernel Dump Test Module) crash/invariant tests.
- Important symbols/configuration:
  - Aggregates `core.o`, `bugs.o`, `heap.o`, `perms.o`, `refcount.o`, `rodata_objcopy.o`, `usercopy.o`, `kstack_erase.o`, `cfi.o`, `fortify.o`, plus `powerpc.o` conditionally.
  - Special objcopy rule renames `.noinstr.text` to `.rodata` for `rodata_objcopy.o`.
  - Removes LTO/rethunk/CFI flags from the rodata test object.
- Dependencies/integration:
  - Driven by `CONFIG_LKDTM`; some subtests depend on architecture/config-specific protections.
- Risks:
  - Build flags are part of the test semantics; changing them can invalidate what a given LKDTM test is trying to prove.
- Study notes:
  - This Makefile is not passive: the custom objcopy target is itself part of the test harness.

## `sources/bpf-next/drivers/misc/lkdtm/bugs.c`
- Purpose: LKDTM crash-test category covering logic bugs, stack corruption/exhaustion, lockups, bounds violations, list corruption, stack guard checks, SMEP/PAC tests, and related destructive validations.
- Important symbols:
  - Initialization: `lkdtm_bugs_init()`, recursion depth logic.
  - Crash/bug entry points: `lkdtm_PANIC`, `lkdtm_BUG`, `lkdtm_EXCEPTION`, `lkdtm_LOOP`, `lkdtm_EXHAUST_STACK`, etc.
  - Mitigation checks: `lkdtm_CORRUPT_STACK*`, `lkdtm_REPORT_STACK_CANARY`, `lkdtm_ARRAY_BOUNDS`, `lkdtm_FAM_BOUNDS`, `lkdtm_PTR_BOUNDS`, `lkdtm_CORRUPT_LIST_*`, `lkdtm_UNSET_SMEP`, `lkdtm_CORRUPT_PAC`.
  - Registration table: `crashtypes[]`, `bugs_crashtypes`.
- Dependencies/integration:
  - Uses many core kernel facilities: hrtimers, stop_machine, sched/CPU APIs, task stacks, UBSAN-related expectations, arch-specific behavior.
  - Consumed by LKDTM core via the exported `bugs_crashtypes` category.
- Risks:
  - Almost every function intentionally crashes, wedges, corrupts, or violates invariants; this code is for hardening verification only.
  - Expected behavior is heavily config- and arch-dependent; many tests emit `XFAIL`/expected-config diagnostics rather than universal pass/fail.
- Study notes:
  - Each `lkdtm_*` function is a standalone fault model.
  - The most interesting modern coverage here is around compiler/runtime-enforced bounds, canaries, guard pages, SMEP, and PAC.

## `sources/bpf-next/drivers/misc/lkdtm/cfi.c`
- Purpose: LKDTM Control Flow Integrity test category covering forward-edge indirect-call CFI and backward-edge return-address protections.
- Important symbols:
  - Forward-edge helpers: `lkdtm_increment_void()`, `lkdtm_increment_int()`, `lkdtm_indirect_call()`, test `lkdtm_CFI_FORWARD_PROTO()`.
  - Backward-edge machinery: `set_return_addr_unchecked()`, `set_return_addr()`, `lkdtm_CFI_BACKWARD()`.
  - Category export: `crashtypes[]`, `cfi_crashtypes`.
- Dependencies/integration:
  - Tied to compiler and arch protections: `CONFIG_CFI`, `CONFIG_ARM64_PTR_AUTH_KERNEL`, `CONFIG_SHADOW_CALL_STACK`, BTI/PAC attributes, and architecture-specific frame layout assumptions.
- Risks:
  - Backward-edge test depends on stack-frame structure and return-address placement; compiler or ABI shifts can invalidate the heuristic.
  - PAC/SCS disabling attributes are intentionally used to manufacture a gadget-like primitive.
- Study notes:
  - Forward-edge test is a prototype mismatch via indirect call.
  - Backward-edge test compares unchecked return-address rewriting with a protected path to show whether PAC/SCS block control-flow redirection.
