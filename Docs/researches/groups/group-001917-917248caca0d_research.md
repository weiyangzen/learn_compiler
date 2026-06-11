## `sources/bpf-next/drivers/i2c/i2c-core-base.c`
- Purpose: main I2C core implementation for bus registration, client lifecycle, probing/matching, transfer entry points, recovery, sysfs instantiation, host-notify IRQ mapping, and adapter/driver enumeration.
- Important symbols: `i2c_bus_type`, `i2c_client_type`, `i2c_adapter_type`; client creation/removal via `i2c_new_client_device()` and `i2c_unregister_device()`; adapter lifecycle via `i2c_add_adapter()`, `i2c_add_numbered_adapter()`, `i2c_del_adapter()`; transfer path `__i2c_transfer()`/`i2c_transfer()`; quirk gate `i2c_check_for_quirks()`; recovery path `i2c_init_recovery()`/`i2c_generic_scl_recovery()`.
- Configuration/data flow: address encoding uses `I2C_ADDR_OFFSET_TEN_BIT` and `I2C_ADDR_OFFSET_SLAVE`; matching order is OF, then ACPI, then `id_table`; sysfs `new_device`/`delete_device` accept encoded addresses and track userspace-created clients in `userspace_clients`; firmware timing defaults come from `i2c_parse_fw_timings()`.
- Dependencies: Linux device core, runtime PM, ACPI/OF helpers, GPIO/pinctrl for recovery, IRQ domains for SMBus Host Notify, debugfs, tracepoints, and helpers declared in `i2c-core.h`.
- Integration role: this is the hub every adapter and client driver depends on; mux children, SMBus emulation, `/dev/i2c-*`, slave helpers, OF population, and alert/host-notify plumbing all terminate here.
- Risks: heavy lifetime/locking complexity around `core_lock`, `bus_lock`, mux recursion, IDR removal, and delayed `device_unregister()` completion; subtle error unwinding in probe/recovery/client registration; address-busy checks must stay consistent across mux parent/child traversal.
- Study notes: trace the normal path `i2c_add_adapter()` -> `i2c_register_adapter()` -> firmware/device registration -> driver probing, then separately trace `i2c_new_client_device()` and `i2c_transfer()` to understand the core object and I/O model.

## `sources/bpf-next/drivers/i2c/i2c-core-of-prober.c`
- Purpose: helper for board designs that describe multiple mutually exclusive I2C components in DT and need runtime selection by probing which address responds.
- Important symbols: `i2c_of_probe_component()` is the main entry; `i2c_of_probe_enable_node()` flips a DT node `status` to `"okay"` through an `of_changeset`; `i2c_of_probe_simple_*` helpers acquire/enable a regulator and/or GPIO around probing.
- Configuration/data flow: selection keys come from `struct i2c_of_probe_cfg` and optional `ops`; the code assumes node names share a common prefix `type`, live under one I2C controller, and only one real device of that type exists.
- Dependencies: OF tree walking and dynamic changesets, `of_get_i2c_adapter_by_node()`, SMBus byte reads via `i2c_smbus_xfer()`, optional regulator and GPIO consumers.
- Integration role: not part of generic I2C enumeration; intended for driver probe-time preselection before the actual component driver binds.
- Risks: global `of_find_node_by_name(NULL, type)` is broad and can misfire if unrelated nodes share the same prefix; address probing is simple SMBus byte-read only; changesets are intentionally left alive after success, so lifetime assumptions matter.
- Study notes: compare the generic `i2c_of_probe_component()` control flow with `i2c_of_probe_simple_ops`; the latter shows the intended minimal “power on, assert GPIO, probe, release GPIO early, enable DT node” usage.

## `sources/bpf-next/drivers/i2c/i2c-core-of.c`
- Purpose: OF-specific I2C child discovery, `i2c_board_info` extraction, OF matching, and dynamic DT add/remove handling.
- Important symbols: `of_i2c_get_board_info()`, `of_i2c_register_devices()`, `i2c_of_match_device()`, and `i2c_of_notifier` under `CONFIG_OF_DYNAMIC`.
- Configuration/data flow: reads `reg`, strips `I2C_TEN_BIT_ADDRESS`/`I2C_OWN_SLAVE_ADDRESS`, maps `host-notify` and `wakeup-source` into client flags, and sets `info->fwnode` to the OF node.
- Dependencies: OF helpers, `of_alias_from_compatible()`, core client creation via `i2c_new_client_device()`, and notifier infrastructure for runtime DT reconfiguration.
- Integration role: adapter registration in `i2c-core-base.c` calls `of_i2c_register_devices()` to populate DT-described children; match fallback also supports sysfs-created clients by string-comparing against compatible names.
- Risks: `OF_POPULATED` flag handling is central to avoiding duplicate instantiation; dynamic notifier code must coordinate with `fw_devlink` and reference counts carefully.
- Study notes: the sysfs fallback in `i2c_of_match_device_sysfs()` is easy to miss but explains why a manually created client named like a compatible string can still bind to an OF-table driver.

## `sources/bpf-next/drivers/i2c/i2c-core-slave.c`
- Purpose: core support for I2C slave-mode client registration, callback dispatch, and simple firmware-side slave-mode detection.
- Important symbols: `i2c_slave_register()`, `i2c_slave_unregister()`, `i2c_slave_event()`, `i2c_detect_slave_mode()`.
- Configuration/data flow: registration requires adapter algorithm hooks `reg_slave`/`unreg_slave`; 7-bit slave addresses are strictly validated unless ten-bit is used; callbacks are stored in `client->slave_cb`.
- Dependencies: core lock wrappers `i2c_lock_bus()`/`i2c_unlock_bus()`, adapter algo methods, OF/ACPI fwnode inspection, and `trace/events/i2c_slave.h`.
- Integration role: used by slave-mode drivers such as the EEPROM simulator and testunit; also used by SMBus host-notify slave emulation in `i2c-smbus.c`.
- Risks: slave-capable adapters are optional, so callers must handle `-EOPNOTSUPP`; address-collision warnings are advisory if `I2C_CLIENT_SLAVE` flag is absent.
- Study notes: this file is deliberately small; most behavior lives in adapter-specific `reg_slave` implementations and per-client callbacks.

## `sources/bpf-next/drivers/i2c/i2c-core-smbus.c`
- Purpose: always-built SMBus protocol support and I2C-based emulation fallback for adapters without native SMBus transactions.
- Important symbols: CRC/PEC helpers `i2c_smbus_pec()` and friends; public convenience calls like `i2c_smbus_read_byte_data()`; core transfer functions `i2c_smbus_xfer()` and `__i2c_smbus_xfer()`; emulation engine `i2c_smbus_xfer_emulated()`.
- Configuration/data flow: emulation builds `struct i2c_msg` arrays for each SMBus protocol, optionally appends/checks PEC, allocates DMA-safe buffers for block transfers, and falls back only if adapter native `smbus_xfer` returns `-EOPNOTSUPP`.
- Dependencies: core I2C transfer path, adapter algo hooks, tracepoints in `trace/events/smbus.h`, and helpers from `i2c-core.h`.
- Integration role: this is the user-facing SMBus library most client drivers call; higher-level SMBus alert/SPD helpers in `i2c-smbus.c` sit on top of it.
- Risks: emulation has many protocol-specific length rules and buffer ownership cases; invalid block lengths are rejected early, but `I2C_M_RECV_LEN` semantics and PEC adjustment are subtle.
- Study notes: read `__i2c_smbus_xfer()` first, then `i2c_smbus_xfer_emulated()` protocol by protocol; it mirrors the SMBus API surface and shows exactly when the core uses native versus emulated operations.

## `sources/bpf-next/drivers/i2c/i2c-core.h`
- Purpose: internal header exposing shared core globals, feature stubs, and inline helpers for locking and suspended-adapter checks.
- Important symbols: `__i2c_board_lock`, `__i2c_board_list`, `__i2c_first_dynamic_bus_num`; `i2c_in_atomic_xfer_mode()`, `__i2c_lock_bus_helper()`, `__i2c_check_suspended()`.
- Configuration/data flow: ACPI, ACPI OpRegion, OF, and SMBus-alert support are compiled behind `CONFIG_*`/`IS_ENABLED()` guards with inline no-op stubs when absent.
- Dependencies: kernel config, rwsem, adapter bus locks, and the external subsystems named by the stubs.
- Integration role: included by the split core implementation files to keep cross-file internal contracts consistent.
- Risks: the atomic-transfer heuristic depends on system state and preemptibility/IRQ state; callers relying on these helpers must understand they can return `-EAGAIN` instead of sleeping.
- Study notes: this file is the quickest map of optional I2C core subfeatures and where adapter suspend/atomic behavior is enforced.

## `sources/bpf-next/drivers/i2c/i2c-dev.c`
- Purpose: `/dev/i2c-*` character-device interface exposing raw I2C/SMBus access to userspace.
- Important symbols: `struct i2c_dev`; file ops `i2cdev_read()`, `i2cdev_write()`, `i2cdev_ioctl()`; ioctl helpers `i2cdev_ioctl_rdwr()` and `i2cdev_ioctl_smbus()`; bus notifier hooks that create/remove device nodes per adapter.
- Configuration/data flow: open allocates an anonymous unregistered `i2c_client`; `I2C_SLAVE`/`I2C_TENBIT`/`I2C_PEC` mutate only that per-fd client; `I2C_RDWR` copies message arrays and payloads from userspace and marks them `I2C_M_DMA_SAFE`.
- Dependencies: core adapter lookup via `i2c_get_adapter()`, transfer/SMBus entry points, class/cdev infrastructure, compat ioctl translation, and bus notifications from `i2c_bus_type`.
- Integration role: bridges userspace tools and test code into the same adapter transfer paths the kernel uses.
- Risks: address-busy policy intentionally differs from core instantiation rules by allowing access to unbound clients; large-copy and `I2C_M_RECV_LEN` handling are correctness-sensitive; timeouts/retries are set on the shared adapter, not just one fd.
- Study notes: focus on ioctl paths, not `read()`/`write()`, because `I2C_RDWR` and `I2C_SMBUS` are the richer ABI and explain how userspace maps onto kernel I2C messages.

## `sources/bpf-next/drivers/i2c/i2c-mux.c`
- Purpose: generic infrastructure for representing muxed/arbitrated/gated bus segments as child `i2c_adapter`s.
- Important symbols: `i2c_mux_alloc()`, `i2c_mux_add_adapter()`, `i2c_mux_del_adapters()`, `i2c_root_adapter()`, plus the private xfer shims `i2c_mux_master_xfer()`/`__i2c_mux_master_xfer()` and SMBus equivalents.
- Configuration/data flow: each child channel gets `struct i2c_mux_priv` containing a synthetic adapter and algorithm; select/deselect callbacks wrap parent transfers; lock behavior differs between `I2C_MUX_LOCKED` and parent-lock-only modes.
- Dependencies: core transfer and SMBus functions, adapter depth/locking helpers, OF/ACPI metadata propagation, and sysfs links between mux device and channel adapters.
- Integration role: every concrete mux driver in `drivers/i2c/muxes/` builds on this layer instead of reimplementing child adapters.
- Risks: nested locking is subtle; wrong use of locked vs unlocked callbacks can deadlock or recurse into the parent bus incorrectly; OF node selection logic supports multiple DT styles and is easy to misread.
- Study notes: the core design is “child adapter as proxy”; understanding `algo_data -> muxc -> parent` makes the concrete mux drivers much easier to follow.

## `sources/bpf-next/drivers/i2c/i2c-slave-eeprom.c`
- Purpose: slave-mode EEPROM simulator exposing backing storage through sysfs and serving bytes over I2C slave callbacks.
- Important symbols: `struct eeprom_data`, `i2c_slave_eeprom_slave_cb()`, binary sysfs attribute `slave-eeprom`, `I2C_SLAVE_DEVICE_MAGIC()`-encoded device IDs.
- Configuration/data flow: ID `driver_data` encodes capacity, 8-bit vs 16-bit address mode, and read-only flag; initial contents come from optional `firmware-name`, otherwise buffer is filled with `0xff`.
- Dependencies: slave-core registration, sysfs bin attributes, firmware loading, and spinlocks for concurrent sysfs/I2C access.
- Integration role: a test/simulation client driver exercising slave-mode infrastructure and providing a controllable EEPROM-like endpoint.
- Risks: callback behavior around partial address writes is explicitly called out as a FIXME; read-only is enforced only on slave write path, not sysfs writes.
- Study notes: the event callback is the whole device model; track `idx_write_cnt`, `buffer_idx`, and `address_mask` to see how sequential EEPROM semantics are approximated.

## `sources/bpf-next/drivers/i2c/i2c-slave-testunit.c`
- Purpose: slave-mode test device that accepts register-style commands and asynchronously triggers various bus behaviors for exercising the stack.
- Important symbols: command enum `testunit_cmds`, state struct `testunit_data`, main callback `i2c_slave_testunit_slave_cb()`, worker `i2c_slave_testunit_work()`, alternate SMBALERT callback `i2c_slave_testunit_smbalert_cb()`.
- Configuration/data flow: four writable registers define command, payload, and delay; `STOP` after four bytes schedules deferred work; read behavior depends on command and in-process state.
- Dependencies: slave-core registration, workqueues, optional GPIO for SMBALERT request simulation, and regular master-side `i2c_transfer()` for generated traffic.
- Integration role: targeted test harness for host-notify, block-proc-call style behavior, repeated-start version reads, SMBALERT, and generic read transactions.
- Risks: the flag handling uses `test_bit(TU_FLAG_IN_PROCESS | TU_FLAG_NACK, ...)`, which treats the ORed value as one bit index rather than “either bit set”; that is worth reviewing closely as a likely bug or at least suspicious logic.
- Study notes: this file is useful for understanding expected slave callback sequencing because it encodes behavior on every `I2C_SLAVE_*` event and then drives follow-up master actions in a worker.

## `sources/bpf-next/drivers/i2c/i2c-smbus.c`
- Purpose: extra SMBus-oriented features layered on the always-built SMBus core: SMBALERT handling, SMBus host-notify slave emulation, and DMI-based SPD auto-instantiation.
- Important symbols: alert driver `smbalert_driver`; alert dispatch helpers `smbus_do_alert()`/`smbus_do_alert_force()` and `i2c_handle_smbus_alert()`; host-notify helpers `i2c_new_slave_host_notify_device()`/`i2c_free_slave_host_notify_device()`; SPD helpers `i2c_register_spd_*()`.
- Configuration/data flow: SMBALERT uses ARA address `0x0c`, threaded IRQ or GPIO-derived IRQ, and per-device driver `alert()` callbacks; host-notify uses a slave client at `0x08`; SPD selection maps DMI memory types to driver names like `spd`, `ee1004`, or `spd5118`.
- Dependencies: SMBus byte operations, slave-core support under `CONFIG_I2C_SLAVE`, GPIO/IRQ infrastructure, DMI under `CONFIG_DMI`, and driver callbacks on bound I2C client drivers.
- Integration role: optional subsystem pieces that concrete platform adapters can enable automatically from `i2c-core-base.c` via `i2c_setup_smbus_alert()` or via explicit helper calls.
- Risks: alert routing falls back to broadcasting handlers if repeated unresolved alerts occur; SPD auto-instantiation is heuristic and intentionally limited to certain memory types and slot counts.
- Study notes: separate the three concerns mentally: ARA/alerts, host-notify slave reception, and SPD enumeration are independent features sharing this file.

## `sources/bpf-next/drivers/i2c/i2c-stub.c`
- Purpose: virtual SMBus/I2C chip emulator used for testing client drivers against a synthetic adapter and synthetic devices.
- Important symbols: module params `chip_addr[]`, `functionality`, banking params `bank_reg[]`/`bank_mask[]`/`bank_start[]`/`bank_end[]`; transfer engine `stub_xfer()`; global adapter `stub_adapter`.
- Configuration/data flow: up to 10 chips are created; each chip tracks a byte pointer, 256 word registers, optional banked register storage, and optional SMBus block payloads remembered per command.
- Dependencies: only the SMBus adapter interface; the stub exposes an adapter via `i2c_add_adapter()` and handles transactions internally without backing hardware.
- Integration role: good for regression and functional testing of SMBus client behavior, especially block commands and banked register maps.
- Risks: only the functionality bits selected by the module parameter are advertised; semantics are intentionally simplified and may not match hardware edge cases; bank masks assume contiguous bits.
- Study notes: `stub_xfer()` is effectively a compact reference model for how common SMBus operations mutate device state.

## `sources/bpf-next/drivers/i2c/muxes/Kconfig`
- Purpose: Kconfig menu for optional concrete I2C mux/arbitrator/demux drivers.
- Important symbols/configuration: `I2C_ARB_GPIO_CHALLENGE`, `I2C_MUX_GPIO`, `I2C_MUX_GPMUX`, `I2C_MUX_LTC4306`, `I2C_MUX_PCA9541`, `I2C_MUX_PCA954x`, `I2C_MUX_PINCTRL`, `I2C_MUX_REG`, `I2C_DEMUX_PINCTRL`, `I2C_MUX_MLXCPLD`, `I2C_MUX_MULE`.
- Dependencies: entries gate drivers on subsystems like `GPIOLIB`, `OF`, `PINCTRL`, `HAS_IOMEM`, `MULTIPLEXER`, or specific sensor options.
- Integration role: build-time surface for the generic `i2c-mux.c` consumers.
- Risks: `depends on` vs `select` patterns matter for whether required helper subsystems are pulled in automatically; `I2C_DEMUX_PINCTRL` also selects `OF_DYNAMIC`, which implies runtime DT mutation.
- Study notes: pairing this file with `Makefile` shows exactly which object is produced for each symbol and which drivers are OF-only versus generic.

## `sources/bpf-next/drivers/i2c/muxes/Makefile`
- Purpose: object list for concrete mux/demux/arbitrator drivers.
- Important symbols/configuration: each `obj-$(CONFIG_...) += file.o` maps a Kconfig symbol to a compilation unit; `ccflags-$(CONFIG_I2C_DEBUG_BUS) := -DDEBUG` enables extra debug logging across this directory.
- Dependencies: driven entirely by Kconfig symbols from the sibling `Kconfig`.
- Integration role: build glue only, but useful for confirming which implementation file backs each config option.
- Risks: none in runtime behavior; only build composition.
- Study notes: use together with Kconfig when navigating from a config symbol to actual code.

## `sources/bpf-next/drivers/i2c/muxes/i2c-arb-gpio-challenge.c`
- Purpose: GPIO-based two-master arbitration driver implemented as a single-channel I2C arbitrator/mux.
- Important symbols: `struct i2c_arbitrator_data`; select/deselect callbacks `i2c_arbitrator_select()` and `i2c_arbitrator_deselect()`; platform probe that allocates an `i2c_mux_core` with `I2C_MUX_ARBITRATOR`.
- Configuration/data flow: DT supplies `our-claim`, `their-claim`, optional timing properties `slew-delay-us`, `wait-retry-us`, `wait-free-us`, and `i2c-parent`.
- Dependencies: GPIO descriptors, OF parsing, generic mux core, and the parent adapter fetched from DT.
- Integration role: exposes the arbitrated shared bus as one child adapter whose every transfer first claims the bus through the GPIO protocol.
- Risks: protocol assumes exactly one competing master and polling-based synchronization; timing properties directly affect fairness and timeout behavior.
- Study notes: this is a clean example of using the mux framework for arbitration rather than channel selection.

## `sources/bpf-next/drivers/i2c/muxes/i2c-demux-pinctrl.c`
- Purpose: pinctrl-driven “demux” that switches which upstream master is active and exposes the current choice as a single synthetic adapter plus sysfs controls.
- Important symbols: `struct i2c_demux_pinctrl_priv`, `i2c_demux_activate_master()`, `i2c_demux_deactivate_master()`, `current_master`/`available_masters` sysfs attributes.
- Configuration/data flow: probe reads multiple `i2c-parent` phandles and `i2c-bus-name`; per-channel `of_changeset`s force one parent node `status = "ok"` at a time before fetching the active adapter and selecting the matching pinctrl state.
- Dependencies: OF dynamic changesets, pinctrl, runtime PM helpers, and core adapter add/del APIs.
- Integration role: unlike normal muxes, it swaps the backing master adapter itself rather than selecting a downstream channel on one master.
- Risks: runtime DT mutation and adapter replacement are invasive; error paths must revert changesets and drop adapter refs cleanly; sysfs-triggered master changes can invalidate assumptions in users.
- Study notes: the distinction between “mux” and “demux” here is architectural: one exposed bus, multiple potential parents.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpio.c`
- Purpose: generic GPIO-controlled downstream mux driver.
- Important symbols: private `struct gpiomux`, GPIO setter `i2c_mux_gpio_set()`, select/deselect callbacks, firmware parser `i2c_mux_gpio_probe_fw()`.
- Configuration/data flow: parent bus comes from DT `i2c-parent` or ACPI parentage; channel values come from child `reg`/ACPI local address; `idle-state` and `settle-time-us` are optional; child adapters are added per configured mux value.
- Dependencies: GPIO descriptor arrays, OF/ACPI discovery, generic mux core, and root-adapter comparison to decide whether `mux_locked` is safe.
- Integration role: common simple mux implementation for boards where selection is just a binary GPIO value.
- Risks: `mux_locked` depends on all control GPIOs belonging to the same root I2C hierarchy; firmware-derived channel values must match actual GPIO encoding.
- Study notes: compare with `i2c-mux-gpmux.c`: this file owns GPIO bit patterns directly, while `gpmux` delegates state control to the mux subsystem.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpmux.c`
- Purpose: I2C mux driver that uses the generic mux-controller subsystem instead of raw GPIOs or device-specific registers.
- Important symbols: `struct mux`, `i2c_mux_select()`, `i2c_mux_deselect()`, `mux_parent_adapter()`, platform probe iterating child `reg` values.
- Configuration/data flow: DT provides `i2c-parent` plus child `reg` channel numbers; optional `mux-locked` boolean is copied into the generic mux core.
- Dependencies: mux-controller consumer API, OF, generic I2C mux core.
- Integration role: adapter factory for systems that already model the selector as a reusable `mux_control`.
- Risks: channel `reg` must be within `mux_control_states()`; deselect is skipped after a failed select to avoid undoing unknown state.
- Study notes: this is one of the thin wrappers in the directory; most logic is “translate DT channel numbers into mux-control selects plus child adapters.”

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-ltc4306.c`
- Purpose: driver for LTC4305/LTC4306 mux/switch chips, including optional GPIO exposure on LTC4306.
- Important symbols: chip descriptors in `chips[]`; register definitions like `LTC_REG_SWITCH`; mux callbacks `ltc4306_select_mux()`/`ltc4306_deselect_mux()`; GPIO chip methods backed by regmap.
- Configuration/data flow: OF or `i2c_device_id` selects chip variant; optional properties enable upstream/downstream accelerators and idle disconnect; optional `enable` GPIO resets/enables the chip.
- Dependencies: regmap over I2C, generic mux core with `I2C_MUX_LOCKED`, optional gpiolib integration, OF/property helpers.
- Integration role: concrete chip driver building child adapters through the generic mux core while also exporting chip GPIOs when supported.
- Risks: probe treats inability to write/read config/switch registers as absence; GPIO direction/config semantics depend on chip bit layout and regmap writes succeeding.
- Study notes: useful example of a mux device that is both an I2C mux and a GPIO provider.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-mlxcpld.c`
- Purpose: Mellanox CPLD-backed mux selector using a parent I2C client’s register space to switch channels.
- Important symbols: `struct mlxcpld_mux`, low-level unlocked write helper `mlxcpld_mux_reg_write()`, select/deselect callbacks, platform-data-driven probe.
- Configuration/data flow: platform data supplies `reg_size`, `sel_reg_addr`, `num_adaps`, `chan_ids[]`, and optional `completion_notify`; one-byte selectors use SMBus byte-data, two-byte selectors use raw I2C message writes.
- Dependencies: parent `i2c_client`, generic mux core, and Mellanox platform data definitions.
- Integration role: board/platform-specific mux layer for CPLD-controlled channel routing.
- Risks: no DT/ACPI path here; correctness depends on platform data; unlocked register writes intentionally bypass higher-level transfer wrappers to avoid double-locking.
- Study notes: a good example of when mux drivers must call `__i2c_*` primitives directly because the select operation itself happens on the same adapter being locked for the eventual downstream transfer.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-mule.c`
- Purpose: mux driver for Theobroma Mule firmware, using a special config register on the parent device to route emulated I2C devices.
- Important symbols: config register constants `MULE_I2C_MUX_CONFIG_REG`/`MULE_I2C_MUX_DEFAULT_DEV`; callbacks `mule_i2c_mux_select()` and `mule_i2c_mux_deselect()`; cleanup action `mule_i2c_mux_remove()`.
- Configuration/data flow: each child DT node’s `reg` becomes a device selector; probe performs write/readback on config register to detect older firmware with incomplete mux support.
- Dependencies: parent client regmap, generic mux core with `I2C_MUX_LOCKED`, OF child iteration, devm action cleanup.
- Integration role: firmware-specific mux that may selectively expose only supported child devices depending on Mule firmware capabilities.
- Risks: “old firmware” detection is heuristic (`readback != default`); unsupported child devices are only warned and skipped, so topology can degrade silently.
- Study notes: unlike most mux drivers, this one actively probes mux feature support per child before adding adapters.

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-pca9541.c`
- Purpose: PCA9541 two-master bus selector driver modeled as a single-channel I2C arbitrator.
- Important symbols: PCA9541 register/bit definitions; low-level unlocked accessors `pca9541_reg_read()`/`pca9541_reg_write()`; arbitration state machine `pca9541_arbitrate()`; mux callbacks `pca9541_select_chan()`/`pca9541_release_chan()`.
- Configuration/data flow: arbitration logic tracks `select_timeout` and `arb_timeout`, interprets control/status bits, requests ownership with `NTESTON`, and can eventually force ownership with `BUSINIT`.
- Dependencies: SMBus byte-data capability on the parent adapter, generic mux core with `I2C_MUX_ARBITRATOR`, optional OF compatible match.
- Integration role: wraps the PCA9541 ownership protocol so clients on the shared downstream bus can use a normal adapter abstraction.
- Risks: arbitration relies on repeated timed polling and forced-bus-reset fallback; low-level accesses deliberately use `__i2c_smbus_xfer()` because select/release happen under adapter locking.
- Study notes: this is the most involved arbitration driver in the subset; reading the comment table before the state machine materially helps.
