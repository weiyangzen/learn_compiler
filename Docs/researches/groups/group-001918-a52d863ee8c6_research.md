## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-pca954x.c`
- Purpose: I2C mux/switch driver for NXP PCA954x/PCA984x and compatible Maxim MAX735x/MAX736x parts. It exposes downstream channels as child I2C adapters through `i2c-mux`.
- Important symbols/config: `chips[]` is the device capability table (`nchans`, mux vs switch, `enable` bit, IRQ support, optional `i2c_device_identity` checks). `pca954x_regval()` encodes channel selection differently for muxes vs switches. `idle_state` supports `MUX_IDLE_AS_IS`, `MUX_IDLE_DISCONNECT`, or a fixed channel.
- Dependencies: Linux I2C core/SMBus helpers, `i2c-mux` core, regulator/reset/gpio frameworks, DT/OF matching, IRQ domains, device properties like `idle-state`, `i2c-mux-idle-disconnect`, and Maxim-specific booleans.
- Integration role: `pca954x_probe()` powers the chip, optionally deasserts reset, validates device identity, initializes the register, optionally builds a nested IRQ domain, then creates one adapter per channel. Resume replays `pca954x_init()` to restore hardware state.
- Risks: channel state caching (`last_chan`) assumes exclusive control of the chip register; writes on probe/resume are used as presence tests and can fail as `-ENODEV`; IRQ support exists only for chips flagged `has_irq`; MAX7357 enhanced mode depends on `I2C_FUNC_SMBUS_WRITE_BYTE_DATA`.
- Study notes: `pca954x_reg_write()` intentionally bypasses the normal transfer path to avoid re-locking the parent adapter; sysfs `idle_state` mutates live hardware under `i2c_lock_bus()`; cleanup disables the regulator and disposes IRQ mappings.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-pinctrl.c`
- Purpose: software I2C mux that switches bus routing by selecting pinctrl states instead of programming a mux chip.
- Important symbols/config: `struct i2c_mux_pinctrl` stores the `pinctrl` handle plus one `pinctrl_state *` per channel; `"idle"` is a special last `pinctrl-names` entry and enables `deselect`.
- Dependencies: platform driver model, OF properties `i2c-parent` and `pinctrl-names`, pinctrl consumer API, and an internal pinctrl-core structure (`struct pinctrl_setting`) via `../../pinctrl/core.h`.
- Integration role: probe resolves the parent I2C adapter, allocates an `i2c_mux_core`, looks up each named pinctrl state, checks whether all states map back to the same root I2C adapter, and creates one child adapter per non-idle state.
- Risks: relies on pinctrl internal data structures, so this driver is tightly coupled to pinctrl core internals; `"idle"` must be last or probe fails; mux locking is disabled if states do not share one root adapter.
- Study notes: `i2c_mux_pinctrl_root_adapter()` is the key safety check for `mux_locked`; remove only tears down child adapters and drops the parent adapter reference.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-reg.c`
- Purpose: generic I2C mux controlled by writing a single MMIO register value per channel.
- Important symbols/config: `struct regmux` wraps `i2c_mux_reg_platform_data`; `i2c_mux_reg_set()` handles 1/2/4-byte registers, endianness, and optional posted-write flush reads; `idle_in_use` enables a deselect writeback to `idle`.
- Dependencies: platform data or DT, OF address parsing, MMIO accessors, `i2c-mux` core, `linux/platform_data/i2c-mux-reg.h`.
- Integration role: DT parsing fills parent adapter ID, per-channel selector values from child `reg` properties, endianness flags, optional `idle-state`, and optionally maps the control register. Probe then creates one I2C child adapter per configured selector.
- Risks: selector writes are raw numeric values from firmware; invalid `reg_size` rejects probe; if no mapped register is available, probe falls back to platform resources, so misdescribed hardware can fail late.
- Study notes: posted-write readback is skipped for `write_only`; child adapter numbers can be offset via `base_nr`; DT code derives host endianness at compile time if explicit flags are absent.

## `sources/bpf-next/drivers/i3c/Kconfig`
- Purpose: top-level Kconfig entry for the I3C subsystem.
- Important symbols/config: `I3C` enables the core and selects `I2C`; `I3C_OR_I2C` is a helper tristate for drivers that can bind on either host type via `module_i3c_i2c_driver()`.
- Dependencies: `drivers/i3c/master/Kconfig` is included only when `I3C` is enabled.
- Integration role: controls whether `drivers/i3c/device.c` and `master.c` build, and whether master-controller subdrivers become selectable.
- Risks: `I3C_OR_I2C` intentionally prevents built-in drivers when `CONFIG_I3C=m`; downstream Kconfig entries must depend on it explicitly to get correct linkage behavior.
- Study notes: the help text frames I3C as backward-compatible with I2C but adds dynamic addressing, higher speed, and native interrupts.

## `sources/bpf-next/drivers/i3c/Makefile`
- Purpose: build glue for the I3C core.
- Important symbols/config: `i3c-y := device.o master.o`; `obj-$(CONFIG_I3C) += i3c.o` builds the core object and `master/` subdirectory.
- Dependencies: gated entirely by `CONFIG_I3C`.
- Integration role: couples the exported device-facing APIs in `device.c` with the core bus/master implementation in `master.c`.
- Risks: none in logic; it is straightforward build composition.
- Study notes: the split implies `device.o` is the public API layer and `master.o` holds the actual subsystem state machine.

## `sources/bpf-next/drivers/i3c/device.c`
- Purpose: exported API layer for I3C client drivers and driver registration.
- Important symbols/config: transfer helpers (`i3c_device_do_xfers()`, `i3c_device_do_setdasa()`), IBI lifecycle (`request/enable/disable/free`), ID matching (`i3c_device_match_id()`), `i3c_driver_register_with_owner()`.
- Dependencies: internal locking/runtime-PM helpers from `internals.h`, `struct i3c_dev_desc` ownership maintained by the core, and PID field macros from public I3C headers.
- Integration role: wraps core operations with bus runtime-PM and normal-use locking, translating between `struct i3c_device` seen by client drivers and internal descriptors used by master controllers.
- Risks: most APIs return `-ENOENT` if `dev->desc` disappeared; `i3c_device_disable_ibi()` and `enable_ibi()` have asymmetric runtime-PM put logic tied to `i3c_bus_rpm_ibi_allowed()`; `i3c_device_do_xfers()` validates only nonzero length and `data.in`, so callers must pass the right union member for writes.
- Study notes: `i3c_device_match_id()` refuses part/extra-info matches when the PID lower 32 bits are randomized; supported transfer modes are computed from master HDR capabilities plus mandatory SDR.

## `sources/bpf-next/drivers/i3c/internals.h`
- Purpose: private declarations shared between I3C core source files plus inline FIFO helpers.
- Important symbols/config: runtime-PM helpers, bus read/write lock helpers, locked device operations, `i3c_writel_fifo()` and `i3c_readl_fifo()`.
- Dependencies: `linux/i3c/master.h`, MMIO helpers, and `memcpy`.
- Integration role: defines the internal contract between `device.c`, `master.c`, and hardware drivers that use the FIFO helpers.
- Risks: FIFO helpers rely on pointer arithmetic on `void *`/`const void *` as used in kernel style; incorrect `nbytes` or FIFO width assumptions would silently corrupt tail bytes.
- Study notes: the helpers deliberately use `writesl()/readsl()` even for tail fragments to preserve FIFO byte order on big-endian systems.

## `sources/bpf-next/drivers/i3c/master.c`
- Purpose: central I3C core implementation: bus registration, device discovery, CCC orchestration, IBI infrastructure, I2C compatibility adapter exposure, sysfs, and master-controller registration.
- Important symbols/config: bus locks (`i3c_bus_maintenance_lock()` vs `i3c_bus_normaluse_lock()`), address-slot bookkeeping, DAA flow (`i3c_master_do_daa[_ext]()`), master registration/unregistration, generic IBI pool helpers, sysfs attributes (`mode`, `current_master`, `hotjoin`, `do_daa`, etc.).
- Dependencies: Linux device/bus model, notifier chains, runtime PM, OF population, I2C core, workqueues, DMA API, and master-controller ops supplied by hardware drivers.
- Integration role: this is the subsystem hub. Hardware master drivers call `i3c_master_register()` with ops; client drivers use exported APIs from `device.c`; the core manages bus topology, dynamic/static address conflicts, device objects, I2C child adapter bridging, and hot-join/IBI handling.
- Risks: many flows assume callers hold the correct bus lock; dynamic-address reservation is subtle because `init_dyn_addr` uses an extended slot status to preserve preferred addresses; duplicate-device recovery in `i3c_master_add_i3c_dev_locked()` tries to preserve device objects and IBI state across readdressing, which is correctness-critical; several cleanup paths depend on runtime-PM availability.
- Study notes: `i3c_master_bus_init()` mirrors the spec order closely; address-slot management is a core concept worth tracing first; the I2C bridge uses a notifier on the I2C bus to keep runtime-created clients mirrored into the I3C master’s internal tables.

## `sources/bpf-next/drivers/i3c/master/Kconfig`
- Purpose: Kconfig menu for concrete I3C master-controller drivers.
- Important symbols/config: entries for ADI, Cadence, Synopsys DW, ASPEED AST2600, Silvaco, MIPI HCI, HCI PCI, and Renesas controllers; many depend on `HAS_IOMEM`, some on platform architecture or `PCI`.
- Dependencies: `AST2600_I3C_MASTER` depends on `DW_I3C_MASTER`; `MIPI_I3C_HCI_PCI` depends on `MIPI_I3C_HCI` and selects `MFD_CORE`.
- Integration role: exposes hardware backends that plug into the generic core in `master.c`.
- Risks: some drivers are architecture-restricted because they need `readsl()/writesl()` or specific platform support; HCI is explicitly marked experimental.
- Study notes: the help text often reveals whether a driver is standalone or a wrapper over another IP block, e.g. AST2600 over DW.

## `sources/bpf-next/drivers/i3c/master/Makefile`
- Purpose: build map for I3C master-controller backends.
- Important symbols/config: one object per controller family, plus `mipi-i3c-hci/` as a subdirectory.
- Dependencies: each object is gated by its matching Kconfig symbol.
- Integration role: ties hardware-specific controllers into the I3C core build.
- Risks: none in runtime logic.
- Study notes: `ast2600-i3c-master.o` is layered on top of `dw-i3c-master.o`, matching the Kconfig dependency.

## `sources/bpf-next/drivers/i3c/master/adi-i3c-master.c`
- Purpose: Analog Devices I3C master-controller driver for an AXI-backed IP block.
- Important symbols/config: register map around `REG_CMD_FIFO`, `REG_CMDR_FIFO`, `REG_IBI_FIFO`, `REG_DEV_CHAR`; transfer objects `adi_i3c_cmd`/`adi_i3c_xfer`; DAA state in `master->daa`; IBI routing via `master->ibi.slots`.
- Dependencies: I3C core/master ops, ADI AXI version macros, clock framework, platform IRQ/MMIO, and internal FIFO helpers from `../internals.h`.
- Integration role: implements the required master ops (`bus_init`, `do_daa`, transfers, CCCs, attach/detach, IBI lifecycle) and registers through `i3c_master_register()`. It also mirrors device info into per-device hardware characteristics with `REG_DEV_CHAR`.
- Risks: command queue completion handling assumes FIFO response order via `ncmds_comp`; DAA discovery ignores return codes from `i3c_master_add_i3c_dev_locked()` and `i3c_master_defslvs_locked()`; `adi_i3c_master_get_rr_slot()` ignores `dyn_addr` and simply allocates the first free hardware slot; the version check calls `dev_err_probe()` but does not return immediately.
- Study notes: the driver uses the generic IBI pool from the core; `adi_i3c_master_upd_i3c_scl_lim()` derives hardware speed grade from discovered device max data-speed CCCs; timeout handling resets `REG_ENABLE` and masks interrupts to abort in-flight transfers.

## `sources/bpf-next/drivers/i3c/master/ast2600-i3c-master.c`
- Purpose: ASPEED AST2600 platform wrapper around the generic DesignWare I3C driver.
- Important symbols/config: AST2600 global-register macros, `sda-pullup-ohms` handling, and the `set_dat_ibi` workaround that forces PEC on IBIs with payloads.
- Dependencies: `syscon`/`regmap`, OF phandle `"aspeed,global-regs"`, `dw-i3c-master.h`, and the common DW probe/remove helpers.
- Integration role: supplies `dw_i3c_platform_ops` to perform AST2600-specific global initialization and DAT-entry mutation before delegating all controller logic to the DW implementation.
- Risks: the PEC workaround intentionally truncates one byte from IBI payloads; invalid pull-up values are diagnosed but probe continues into `dw_i3c_common_probe()`; operation depends on a separate syscon exposing AST2600 global registers.
- Study notes: this file is small because almost all protocol handling lives in the shared DW backend.

## `sources/bpf-next/drivers/i3c/master/dw-i3c-master.c`
- Purpose: generic Synopsys DesignWare/MIPI I3C host-controller driver, including I2C bridging, DAA, CCCs, hot-join, IBIs, runtime PM, and platform quirks.
- Important symbols/config: extensive register definitions, per-transfer structs `dw_i3c_cmd`/`dw_i3c_xfer`, device-address-table management, runtime-PM autosuspend, quirk flags `AMD_I3C_OD_PP_TIMING` and `DW_I3C_DISABLE_RUNTIME_PM_QUIRK`, platform hooks `dw_i3c_platform_ops`.
- Dependencies: I3C core/master ops, clocks, reset control, pinctrl PM, runtime PM, OF/ACPI matching, and `dw-i3c-master.h`.
- Integration role: acts as both a standalone driver and a reusable backend (`dw_i3c_common_probe()/remove()`) for platform wrappers like AST2600. It registers the I3C master, exposes an I2C adapter, manages hardware DAT entries for I3C/I2C devices, and routes IBIs/hot-join into core flows.
- Risks: many code paths depend on queue/FIFO depth limits and reject oversized transfer batches; IBI enable/disable manipulates runtime-PM references asymmetrically; `dw_i3c_master_daa()` pre-fills DAT slots and then infers new devices from response length, so slot bookkeeping is sensitive; suspend/resume must restore timing registers and DAT contents correctly.
- Study notes: start with `dw_i3c_common_probe()`, `dw_i3c_master_bus_init()`, `dw_i3c_master_daa()`, and `dw_i3c_master_irq_handler()`; the backend carefully separates generic protocol handling from platform quirks via `platform_ops`.

## `sources/bpf-next/drivers/i3c/master/dw-i3c-master.h`
- Purpose: shared declarations for the DW backend and wrappers.
- Important symbols/config: `struct dw_i3c_master` holds core state, queue state, DAT mirror, timing registers, quirk flags, and `platform_ops`; `struct dw_i3c_platform_ops` defines platform init and DAT-IBI customization hooks.
- Dependencies: clocks, reset control, `linux/i3c/master.h`.
- Integration role: exposes the reusable backend ABI used by `ast2600-i3c-master.c` and the base DW driver.
- Risks: `DW_I3C_MAX_DEVS` is fixed at 32, so wrappers must match hardware limits; comments note that `devs_lock` only protects `ibi_dev` races, not full DAT mutation.
- Study notes: this header is the compact map of what the DW common layer owns versus what platform wrappers can override.

## `sources/bpf-next/drivers/i3c/master/i3c-master-cdns.c`
- Purpose: Cadence I3C master-controller driver with its own retaining-register model, FIFO-driven transfer engine, and IBI/hot-join support.
- Important symbols/config: register blocks for command/data FIFOs, retaining registers `DEV_ID_RR*`, `SIR_MAP` for IBI routing, `cdns_i3c_xfer` queue, and `cdns_i3c_data.thd_delay_ns` for platform timing.
- Dependencies: I3C core/master ops, clocks, MMIO/IRQ helpers, workqueues, and internal FIFO helpers.
- Integration role: implements the master ops for Cadence hardware, registers via `i3c_master_register()`, manages retaining-register slots for both I3C and I2C devices, handles hot-join asynchronously with a work item, and updates bus speed limits after discovering devices.
- Risks: transfer completion depends on `MST_INT_CMDD_EMP` and command-response IDs matching queued commands; DAA preprograms RR slots and then relies on hardware-active bits to infer discovered devices; IBI demux uses separate slot tables guarded by a spinlock and drops data when no pool slot is available.
- Study notes: `prepare_rr0_dev_address()` shows the hardware’s encoded/parity address format; `cdns_i3c_master_bus_init()` is the best entry point for controller bring-up; `SIR_MAP` programming is central to understanding Cadence IBI enable/disable behavior.

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/Makefile`
- Purpose: build definition for the MIPI I3C HCI driver family.
- Important symbols/config: `mipi-i3c-hci-y` aggregates `core.o`, capability parsing, PIO/DMA backends, command-format versions, DAT/DCT helpers, and quirk handling; PCI support builds separately as `mipi-i3c-hci-pci.o`.
- Dependencies: `CONFIG_MIPI_I3C_HCI` and `CONFIG_MIPI_I3C_HCI_PCI`.
- Integration role: indicates the HCI implementation is modularized by transport mode and spec-version helpers rather than being a single monolithic source file.
- Risks: no runtime logic visible here, but the object split suggests significant internal ABI coupling between HCI subcomponents.
- Study notes: this Makefile is the only visible HCI artifact in the prompt, so it mainly serves as a roadmap for where HCI functionality is partitioned.
