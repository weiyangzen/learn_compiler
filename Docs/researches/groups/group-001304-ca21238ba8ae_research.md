## `sources/bpf-next/drivers/fsi/fsi-scom.c`
Purpose: FSI client driver exposing IBM SCOM access as a character device, with both simple `read`/`write` by file offset and ioctl-based raw access/reset paths.

Important symbols: `struct scom_device` holds `fsi_dev`, `cdev`, mutex, and `dead` flag. Low-level helpers `__put_scom()`/`__get_scom()` talk to `SCOM_DATA{0,1}_REG`, `SCOM_CMD_REG`, and `SCOM_STATUS_REG`; `raw_*` select direct vs indirect XSCOM encodings; `handle_fsi2pib_status()` and `handle_pib_status()` translate hardware status into Linux errno. `scom_ioctl()` serves `FSI_SCOM_CHECK/READ/WRITE/RESET`, while `scom_probe()` allocates a minor via `fsi_get_new_minor()` and registers `/dev/scomN`.

Dependencies/integration: built on the FSI bus/core (`struct fsi_device`, `fsi_device_read/write`, `fsi_driver`, `fsi_cdev_type`) plus UAPI definitions from `<uapi/linux/fsi.h>` for raw access structs and reset flags. It integrates as engine type `FSI_ENGID_SCOM` and OF compatible `ibm,fsi2pib`.

Risks/study notes: indirect form-0 write/read does extra status interpretation through encoded data bits, while form-1 writes allow a different address/data packing and form-1 reads are rejected with `-ENXIO`. User ABI is strict: read/write length must be exactly `sizeof(u64)`, and the file offset is treated as the SCOM address. Removal is race-aware via `dead` + mutex, but callers should note raw ioctl paths can expose partial hardware status without the higher-level errno mapping.

## `sources/bpf-next/drivers/fsi/fsi-slave.h`
Purpose: private FSI slave descriptor used by drivers under `drivers/fsi/`.

Important symbols: `struct fsi_slave` embeds `struct device` and `struct cdev`, tracks topology (`master`, `id`, `link`), identification (`cfam_id`, `chip_id`), address-space `size`, and timing parameters `t_send_delay` / `t_echo_delay`. `to_fsi_slave()` is the standard container helper.

Dependencies/integration: depends on generic Linux device and cdev infrastructure plus a forward declaration of `struct fsi_master`. It is a common internal bridge between bus-level FSI objects and per-driver logic such as `i2cr-scom.c`.

Risks/study notes: header is data-only; lifetime, locking, and char-device semantics are defined elsewhere. The timing fields and `size` are ABI-relevant for lower-level bus access but their constraints are not visible here.

## `sources/bpf-next/drivers/fsi/i2cr-scom.c`
Purpose: alternate SCOM char-device driver layered on an I2C-responder-backed FSI master instead of direct FSI register programming.

Important symbols: `struct i2cr_scom` holds a `device`, `cdev`, and `struct fsi_master_i2cr *`. File ops are minimal: `i2cr_scom_read()`/`write()` require 8-byte transfers and dispatch to `fsi_master_i2cr_read()` / `_write()`, with the file offset cast to a 32-bit address.

Dependencies/integration: depends on `fsi-master-i2cr.h`, `fsi-slave.h`, the FSI char-device type, and the FSI slave’s `master` pointer. `i2cr_scom_probe()` only binds if `is_fsi_master_i2cr(fsi_dev->slave->master)` succeeds, then allocates an FSI minor in the SCOM namespace.

Risks/study notes: unlike `fsi-scom.c`, there is no ioctl/raw-status/reset ABI and no explicit locking beyond what the underlying master provides. `device_initialize(&scom->dev)` is used without a visible custom release callback here, so lifetime conventions depend on `fsi_cdev_type` / device-core behavior outside this excerpt.

## `sources/bpf-next/drivers/fwctl/Kconfig`
Purpose: Kconfig entrypoint for the `fwctl` firmware-access framework and its vendor drivers.

Important symbols/configuration: `menuconfig FWCTL` is the core tristate. Sub-options `FWCTL_BNXT`, `FWCTL_MLX5`, and `FWCTL_PDS` each depend on their vendor core driver (`BNXT`, `MLX5_CORE`, `PDS_CORE`) and describe a user-process firmware/debug/configuration access path.

Dependencies/integration: selecting vendor options builds subdirectories under `drivers/fwctl/`. The core is intentionally generic; per-vendor access control and RPC semantics live in the respective `main.c` files.

Risks/study notes: this is a privileged/debug-oriented subsystem; the help text emphasizes mainstream tooling access but not policy details. Capability/lockdown behavior is enforced in code, not Kconfig.

## `sources/bpf-next/drivers/fwctl/Makefile`
Purpose: build wiring for the fwctl core and vendor backends.

Important symbols/configuration: `obj-$(CONFIG_FWCTL) += fwctl.o` builds the core composite object from `main.o`; vendor config symbols add `bnxt/`, `mlx5/`, and `pds/`.

Dependencies/integration: vendor modules only appear when both the core/vendor Kconfig symbols are enabled. This file makes the core a required anchor for vendor drivers that call exported FWCTL namespace symbols.

Risks/study notes: no conditional linkage magic beyond standard kbuild aggregation. Names suggest each vendor subdir builds a single module.

## `sources/bpf-next/drivers/fwctl/bnxt/Makefile`
Purpose: build file for the Broadcom BNXT fwctl backend.

Important symbols/configuration: `obj-$(CONFIG_FWCTL_BNXT) += bnxt_fwctl.o` and `bnxt_fwctl-y += main.o`.

Dependencies/integration: only built when BNXT vendor fwctl support is enabled. Produces the vendor module that imports the `FWCTL` symbol namespace.

Risks/study notes: trivial kbuild plumbing.

## `sources/bpf-next/drivers/fwctl/bnxt/main.c`
Purpose: BNXT implementation of the fwctl API, exposing selected HWRM firmware commands through the generic fwctl userspace interface.

Important symbols: `struct bnxtctl_uctx` stores per-open capabilities; `struct bnxtctl_dev` wraps `fwctl_device` plus `bnxt_aux_priv`. `bnxtctl_validate_rpc()` is the key policy table mapping many `HWRM_*` request types to minimum `fwctl_rpc_scope`; `bnxtctl_get_timeout()` special-cases slow NVM/reset commands; `bnxtctl_fw_rpc()` validates lengths, allocates a response buffer, serializes on `edev->en_dev_lock`, calls `bnxt_send_msg()`, and preserves firmware error payloads in `struct output`.

Dependencies/integration: depends on BNXT auxiliary bus plumbing, HSI command structs, `bnxt_send_msg()`, and fwctl core callbacks (`open_uctx`, `info`, `fw_rpc`). It registers as auxiliary device `"bnxt_en.fwctl"` and publishes `FWCTL_DEVICE_TYPE_BNXT`.

Risks/study notes: scope enforcement is explicit allowlisting by `req_type`; unknown commands are denied. Error handling intentionally returns response buffers even on command failure if firmware populated `error_code`, which matters for ABI consumers. The code assumes the caller-provided output buffer is at least `sizeof(struct output)` but otherwise lets the user choose response length.

## `sources/bpf-next/drivers/fwctl/main.c`
Purpose: core `fwctl` character-device framework that allocates `/dev/fwctl/fwctlN`, tracks open contexts, copies ioctl payloads, and dispatches vendor RPC/info operations.

Important symbols: `struct fwctl_ucmd` bundles per-ioctl state; `fwctl_cmd_info()` returns generic + driver-specific info blobs; `fwctl_cmd_rpc()` enforces `MAX_RPC_LEN`, gates scopes, taints the kernel on write-level access, copies input/output buffers, and invokes `fwctl->ops->fw_rpc()`. Lifetime and hot-unplug behavior are centered on `fwctl_register()`, `fwctl_unregister()`, `registration_lock`, `uctx_list`, `fwctl_fops_open()`, and `fwctl_fops_release()`.

Dependencies/integration: depends on `<linux/fwctl.h>` and UAPI ioctls from `<uapi/fwctl/fwctl.h>`. Vendor drivers allocate devices with `fwctl_alloc_device(...)`, fill `struct fwctl_ops`, register them, and import exported namespace symbols.

Risks/study notes: capability policy is coarse but deliberate: `FWCTL_RPC_DEBUG_WRITE_FULL` requires `CAP_SYS_RAWIO`; both debug-write scopes taint the kernel once via `add_taint(TAINT_FWCTL, ...)`. Unregister semantics are unusual but important: open FDs stay open, per-open driver contexts are forcibly destroyed, and future ops return `-ENODEV`.

## `sources/bpf-next/drivers/fwctl/mlx5/Makefile`
Purpose: build file for the mlx5 fwctl backend.

Important symbols/configuration: `obj-$(CONFIG_FWCTL_MLX5) += mlx5_fwctl.o` and `mlx5_fwctl-y += main.o`.

Dependencies/integration: gated by `CONFIG_FWCTL_MLX5`; builds the module that integrates mlx5 auxiliary devices with the fwctl core.

Risks/study notes: standard one-object vendor module wiring.

## `sources/bpf-next/drivers/fwctl/mlx5/main.c`
Purpose: mlx5 ConnectX fwctl backend, forwarding a constrained subset of mlx5 firmware mailbox commands through fwctl using a per-open firmware UID.

Important symbols: `struct mlx5ctl_uctx` stores fwctl uctx, granted capabilities, and allocated UID; `mlx5ctl_alloc_uid()` / `mlx5ctl_release_uid()` create/destroy firmware user contexts via mlx5 commands; `mlx5ctl_validate_rpc()` is a large opcode allowlist keyed by `fwctl_rpc_scope`; `mlx5ctl_fw_rpc()` enforces minimum mailbox header sizes, stamps the per-open UID into the input header, and calls `mlx5_cmd_do()`.

Dependencies/integration: depends on mlx5 command macros (`MLX5_GET/SET`, `MLX5_ST_SZ_*`), auxiliary device plumbing, and fwctl core callbacks. It binds auxiliary devices named `MLX5_ADEV_NAME ".fwctl"` and reports `FWCTL_DEVICE_TYPE_MLX5`.

Risks/study notes: the validation comments explicitly say object-allocating commands are excluded because the driver cannot reclaim firmware objects on FD close. Some configuration-scope checks are effectively hardcoded `return true` comments rather than actual `scope >= ...` enforcement, which is worth auditing if scope policy matters. `-EREMOTEIO` from `mlx5_cmd_do()` is treated as a successful transport with device-side error embedded in the reply.

## `sources/bpf-next/drivers/fwctl/pds/Makefile`
Purpose: build file for the AMD/Pensando PDS fwctl backend.

Important symbols/configuration: `obj-$(CONFIG_FWCTL_PDS) += pds_fwctl.o` and `pds_fwctl-y += main.o`.

Dependencies/integration: only built when `CONFIG_FWCTL_PDS` is enabled.

Risks/study notes: standard vendor kbuild file.

## `sources/bpf-next/drivers/fwctl/pds/main.c`
Purpose: PDS fwctl backend that discovers firmware RPC endpoints/operations via adminq, caches operation metadata, and issues indirect DMA-backed RPCs for userspace.

Important symbols: `struct pdsfc_dev` stores fwctl device, PDS aux device, cached identity, root endpoint list, and per-endpoint cached operation lists. `pdsfc_identify()` queries firmware limits; `pdsfc_get_endpoints()` and `pdsfc_get_operations()` fetch query pages and remap firmware scope enums into `fwctl_rpc_scope`; `pdsfc_validate_rpc()` enforces endpoint/op existence plus max request/response sizes; `pdsfc_fw_rpc()` maps user payloads for DMA, sends `PDS_FWCTL_CMD_RPC`, and copies response payload back to user memory.

Dependencies/integration: depends on PDS adminq interfaces, DMA mapping helpers, PDS fwctl UAPI structs, and fwctl core. It binds an auxiliary device named `PDS_CORE_DRV_NAME "." PDS_DEV_TYPE_FWCTL_STR`.

Risks/study notes: `pdsfc_info()` allocates and fills `struct fwctl_info_pds` but never assigns `*length`, which looks like an ABI bug relative to the core’s expectations. `pdsfc_fw_rpc()` assumes the fwctl core passed it a kernel copy of the ioctl payload, yet it still dereferences embedded user pointers with `memdup_user()`/`copy_to_user()`, so the vendor ABI is a mixed inline-plus-pointer contract rather than flat input/output buffers. Endpoint operation cache fill errors collapse to `-ENOMEM` even when `pdsfc_get_operations()` may return other errors.

## `sources/bpf-next/drivers/gnss/Kconfig`
Purpose: Kconfig menu for the GNSS subsystem and its transport-specific drivers.

Important symbols/configuration: `menuconfig GNSS` enables the core. Serial helpers are split into hidden `GNSS_SERIAL` and concrete `GNSS_MTK_SERIAL`, `GNSS_SIRF_SERIAL`, `GNSS_UBX_SERIAL` on `SERIAL_DEV_BUS`; `GNSS_USB` depends on `USB`.

Dependencies/integration: the selected transport modules build against the GNSS core in `drivers/gnss/core.c`, with serial subdrivers also depending on the generic serial layer in `serial.c`.

Risks/study notes: protocol type and power-management differences are entirely in code; Kconfig mostly gates transport families.

## `sources/bpf-next/drivers/gnss/Makefile`
Purpose: build wiring for the GNSS core and transport drivers.

Important symbols/configuration: `gnss.o` is built from `core.o`; `gnss-serial.o`, `gnss-mtk.o`, `gnss-sirf.o`, `gnss-ubx.o`, and `gnss-usb.o` map directly to `serial.c`, `mtk.c`, `sirf.c`, `ubx.c`, and `usb.c`.

Dependencies/integration: `CONFIG_GNSS_SERIAL` is an internal shared layer consumed by MTK and UBX serial drivers, while SiRF implements its own more complex serial/power logic.

Risks/study notes: normal kbuild fan-out; useful for understanding which objects define reusable helpers versus end-user modules.

## `sources/bpf-next/drivers/gnss/core.c`
Purpose: common GNSS char-device core that manages `/dev/gnssN`, open/close reference counting, buffered reads, synchronous raw writes, poll support, sysfs type reporting, and uevent metadata.

Important symbols: `struct gnss_device` is not defined here but is the main object operated on by `gnss_allocate_device()`, `gnss_register_device()`, `gnss_deregister_device()`, and `gnss_insert_raw()`. The read path uses a 4096-byte `kfifo` plus `read_queue`; writes are chunked through `write_raw` using a 1024-byte staging buffer and gated by `GNSS_FLAG_HAS_WRITE_RAW`. `gnss_open()` / `gnss_release()` serialize device `ops->open/close` with `rwsem` and a `count` field.

Dependencies/integration: depends on `<linux/gnss.h>` for the public GNSS device API and is used by both serial and USB drivers. It creates a `gnss` class with a read-only `type` attribute and `GNSS_TYPE=` uevent variable.

Risks/study notes: disconnect handling is asymmetric by API: reads on disconnected devices return `0`, writes return `-EIO`, and later opens fail `-ENODEV`. `gnss_insert_raw()` assumes caller-side serialization and an already-open device; FIFO overflow just truncates via `kfifo_in()` return length.

## `sources/bpf-next/drivers/gnss/mtk.c`
Purpose: Mediatek GNSS serdev driver built on the generic GNSS serial layer, primarily handling regulator-based power control.

Important symbols: `struct mtk_data` holds `vbackup` and `vcc`. `mtk_set_power()` maps GNSS serial PM states to simple regulator enable/disable operations; `mtk_probe()` allocates a `gnss_serial`, sets `GNSS_TYPE_MTK`, acquires regulators, optionally enables backup power, and registers with the generic serial helper.

Dependencies/integration: depends on `serial.h`, serdev, OF matching (`globaltop,pa6h`), and regulator APIs. PM hooks come from shared `gnss_serial_pm_ops`.

Risks/study notes: backup power is enabled only once at probe and disabled on remove/error; runtime PM only toggles `vcc`. No device-specific protocol setup is visible beyond transport and power management.

## `sources/bpf-next/drivers/gnss/serial.c`
Purpose: reusable serdev-backed GNSS transport layer that bridges GNSS core file ops to a serial device and optional subdriver power-management hooks.

Important symbols: `gnss_serial_allocate()` allocates `struct gnss_serial` plus driver-private tailroom and a `gnss_device`, wires `serdev_device_set_client_ops()`, and parses `current-speed` DT property. `gnss_serial_open()`/`close()` open the serdev port and coordinate runtime PM; `gnss_serial_write_raw()` does synchronous writes; `gnss_serial_receive_buf()` pushes received bytes into the GNSS core FIFO. Registration helpers `gnss_serial_register()` / `_deregister()` manage runtime PM or direct power toggling.

Dependencies/integration: used by MTK and UBX drivers via `serial.h`; depends on GNSS core exports, serdev, PM runtime, and optional `gnss_serial_ops->set_power`.

Risks/study notes: write path assumes `serdev_device_write()` returns full completion or error; partial positive returns are treated as failure. PM behavior differs by build: with `CONFIG_PM`, runtime PM drives device power; without it, registration/removal call `set_power()` directly.

## `sources/bpf-next/drivers/gnss/serial.h`
Purpose: private shared header for GNSS serdev drivers.

Important symbols: `struct gnss_serial` packages the `serdev_device`, associated `gnss_device`, configured baud `speed`, optional `gnss_serial_ops`, and flexible-array driver data. `enum gnss_serial_pm_state` standardizes OFF/ACTIVE/STANDBY transitions; `gnss_serial_get_drvdata()` exposes the tail storage.

Dependencies/integration: consumed by `serial.c`, `mtk.c`, and `ubx.c`; exports the shared PM ops and allocation/registration helpers.

Risks/study notes: driver-private storage is raw flexible-array memory, so subdrivers must size and cast it correctly. No locking or refcounting primitives live here.

## `sources/bpf-next/drivers/gnss/sirf.c`
Purpose: SiRFstar serdev GNSS driver with custom power-state management using regulators, optional `on_off` and `wakeup` GPIOs, IRQ-driven wake detection, and runtime/system PM.

Important symbols: `struct sirf_data` tracks serdev/GNSS objects, regulators, GPIOs, IRQ, open state, serial open count, and power waitqueue. `sirf_set_active()` pulses `on_off` and waits for state transitions using either the wakeup GPIO or heuristics based on received data (`SIRF_REPORT_CYCLE`); `sirf_runtime_suspend()` / `_resume()` manage `vcc` and `lna`; `sirf_receive_buf()` doubles as traffic and wake-state detection.

Dependencies/integration: uses GNSS core directly rather than the generic serial helper, because its power sequencing is more specialized. Depends on serdev, GPIO, regulators, runtime PM, and OF compatibles such as `fastrax,uc430`.

Risks/study notes: the no-wakeup GPIO fallback is heuristic and documented as unreliable for long report intervals or power-saving modes. Driver state is split across `gdev_mutex`, `serdev_mutex`, PM state, and IRQ callbacks, so race analysis matters when studying suspend/remove/open interactions.

## `sources/bpf-next/drivers/gnss/ubx.c`
Purpose: u-blox serdev GNSS driver built on the generic GNSS serial layer, with regulator and optional GPIO setup.

Important symbols: `struct ubx_data` only stores `vcc`; `ubx_set_power()` toggles it for ACTIVE vs OFF/STANDBY. `ubx_probe()` allocates a generic `gnss_serial`, sets `GNSS_TYPE_UBX`, acquires `vcc`, optionally enables backup regulator `v-bckp`, deasserts optional `safeboot` and `reset` GPIOs, and registers.

Dependencies/integration: uses `serial.h`, serdev, regulators, optional GPIO descriptors, and OF matches for `u-blox,neo-*`.

Risks/study notes: all actual transport behavior is inherited from `serial.c`; this file is mostly board bring-up. Backup supply is enabled via `devm_regulator_get_enable_optional()` and left devm-managed rather than explicit remove-time disable logic.

## `sources/bpf-next/drivers/gnss/usb.c`
Purpose: generic USB GNSS receiver driver that exposes a GNSS char device backed by bulk URBs.

Important symbols: `struct gnss_usb` stores USB endpoints and GNSS device state. `gnss_usb_rx_complete()` feeds completed bulk-in data into `gnss_insert_raw()` and resubmits the URB; `gnss_usb_open()`/`close()` start and stop the read URB; `gnss_usb_write_raw()` uses `usb_bulk_msg()` for synchronous writes. Probe locates common bulk endpoints, allocates the URB and buffer, sets GNSS type to `GNSS_TYPE_NMEA`, and registers the device.

Dependencies/integration: depends on GNSS core plus the USB stack. Device table currently only matches Sierra Wireless XM1210.

Risks/study notes: receive path drops excess data silently except for a debug message when FIFO insertion is short. Open/close are simple URB submit/kill operations; there is no power-management logic here.

## `sources/bpf-next/drivers/gpib/Kconfig`
Purpose: large Kconfig menu for the GPIB subsystem, its common core, chip helpers, and many board-specific drivers.

Important symbols/configuration: `menuconfig GPIB` gates everything; `GPIB_COMMON` is the shared core. Board drivers select helper chips like `GPIB_TMS9914` or `GPIB_NEC7210`; some depend on PCI/ISA/USB/OF/PCMCIA and `HAS_IOPORT`/`HAS_IOMEM`. `GPIB_PCMCIA` is an internal def_bool derived from board selections.

Dependencies/integration: establishes the modular structure seen in the Makefiles: common core plus per-board directories. Board drivers expose multiple interface variants (accelerated/unaccelerated, PCI/ISA/PCMCIA) in code rather than Kconfig.

Risks/study notes: some help text appears malformed or duplicated, which is documentation noise rather than logic. Selection graph matters because many board drivers depend on the chip-helper submodules to provide protocol operations.

## `sources/bpf-next/drivers/gpib/Makefile`
Purpose: top-level build file for the GPIB subsystem.

Important symbols/configuration: adds `-I$(src)/include` to subdir CFLAGS and conditionally includes many board/helper subdirectories such as `common/`, `nec7210/`, `tms9914/`, `agilent_82350b/`, `agilent_82357a/`, `cb7210/`, and `cec/`.

Dependencies/integration: mirrors the Kconfig layout and makes helper-chip directories build as independent modules when selected.

Risks/study notes: important for include-path resolution because many board drivers include local headers like `gpibP.h`, `nec7210.h`, `tms9914.h`, and bridge-chip headers.

## `sources/bpf-next/drivers/gpib/agilent_82350b/Makefile`
Purpose: build file for the Agilent 82350B family PCI(e) GPIB driver.

Important symbols/configuration: `obj-$(CONFIG_GPIB_AGILENT_82350B) += agilent_82350b.o`.

Dependencies/integration: builds a single module containing the board driver and its multiple registered `gpib_interface` variants.

Risks/study notes: trivial kbuild glue.

## `sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.c`
Purpose: GPIB board driver for Agilent/HP 82350A/82350B/82351A cards, combining TMS9914 protocol logic with board-specific PCI/MMIO, FIFO acceleration, SRAM/BORG handling, and interrupt processing.

Important symbols: accelerated data paths are `agilent_82350b_accel_read()` / `_write()`, which use SRAM/FIFO streaming and wait queues around `EVENT_STATUS_REG` bits. `agilent_82350b_generic_attach()` identifies supported PCI devices, maps model-specific BARs, loads 82350A firmware through the BORG/PLX path if needed, tests SRAM, requests IRQs, initializes registers, and brings the TMS9914 online. Most GPIB operations are wrappers that delegate to `tms9914_*` helpers via the embedded `tms9914_priv`.

Dependencies/integration: heavily depends on helper layers from `tms9914.h`, `gpibP.h`, PCI APIs, PLX9050 register definitions, and board-private register definitions from the companion header. It registers two GPIB interfaces: accelerated and unaccelerated.

Risks/study notes: attach error paths look incomplete in places because mapped BARs/regions may leak if later steps fail before `detach()` runs. 82350A startup is firmware-sensitive: `config->init_data` must exist and have exact expected length. FIFO logic deliberately falls back to single-byte TMS9914 paths for corner cases like EOS detection or final-byte handling.

## `sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.h`
Purpose: private definitions for the Agilent 82350B-family driver.

Important symbols: PCI IDs, BAR indices for 82350A vs 82350B layouts, `enum board_model`, and `struct agilent_82350b_priv` with embedded `tms9914_priv`, mapped BAR pointers, IRQ, mode bits, event bits, and `using_fifos`. It also defines board register offsets, bitfields for mode/event/stream/BORG behavior, and `agilent_82350b_fifo_is_halted()`.

Dependencies/integration: consumed by `agilent_82350b.c` and layered on top of `gpibP.h`, `plx9050.h`, and `tms9914.h`.

Risks/study notes: register enums encode both read/write aliases on the same offset, so callers must preserve access direction context. Static `agilent_82350b_fifo_size` is central to the accelerated path’s chunk sizing.

## `sources/bpf-next/drivers/gpib/agilent_82357a/Makefile`
Purpose: build file for the Agilent 82357A/B USB GPIB adapter driver.

Important symbols/configuration: `obj-$(CONFIG_GPIB_AGILENT_82357A) += agilent_82357a.o`.

Dependencies/integration: produces one USB-backed GPIB module.

Risks/study notes: no special build logic.

## `sources/bpf-next/drivers/gpib/agilent_82357a/agilent_82357a.c`
Purpose: USB GPIB driver for Agilent 82357A/B adapters, implementing register access, bulk read/write commands, interrupt URBs, hotplug bookkeeping, suspend/resume, and registration as a `gpib_interface`.

Important symbols: the file is centered on `struct agilent_82357a_priv` from the header plus several transfer helpers: `agilent_82357a_send_bulk_msg()`, `_receive_bulk_msg()`, `_receive_control_msg()`, `_write_registers()`, and `_read_registers()`. GPIB operations such as `agilent_82357a_read()`, `_generic_write()`, `_take_control()`, `_parallel_poll()`, and `_update_status()` translate core requests into device protocol commands. The separate USB driver probe path merely tracks live interfaces in `agilent_82357a_driver_interfaces[]`; actual binding to a `gpib_board` happens later in `agilent_82357a_attach()`.

Dependencies/integration: depends on the Linux USB stack, GPIB core types (`gpib_board`, `gpib_interface`), TMS9914 register semantics, and custom device protocol constants from the header. It registers both a USB bus driver and a GPIB driver module.

Risks/study notes: concurrency is complex, with distinct locks for hotplug, bulk transfer serialization, URB allocation, control messages, and interrupt URBs. Interface presence is tracked separately from board attachment, so disconnect/suspend paths must null `bus_interface` and kill URBs carefully. Many protocol failures are normalized to `-EIO`, which can hide device-specific causes.

## `sources/bpf-next/drivers/gpib/agilent_82357a/agilent_82357a.h`
Purpose: private protocol/header definitions for the Agilent 82357A/B USB GPIB driver.

Important symbols: USB vendor/device IDs, endpoint numbers, bulk command opcodes, read/write flag bitfields, interrupt flag indices, error/status codes, and control request values. `struct agilent_82357a_priv` stores USB interface pointers, EOS settings, control bits, URBs, locks, timer, and adapter state flags; `struct agilent_82357a_register_pairlet` models register transactions.

Dependencies/integration: used exclusively by `agilent_82357a.c`, alongside `gpibP.h` and `tms9914.h`.

Risks/study notes: comments note “preinit” product IDs for firmware-loading states, but this file alone does not implement firmware upload. Endpoint assignments differ between A and B hardware, which is why attach-time product detection matters.

## `sources/bpf-next/drivers/gpib/cb7210/Makefile`
Purpose: build file for the Measurement Computing / Quancom CB7210-based GPIB driver.

Important symbols/configuration: `obj-$(CONFIG_GPIB_CB7210) += cb7210.o`.

Dependencies/integration: builds the multi-variant driver supporting PCI, ISA, and optionally PCMCIA interfaces.

Risks/study notes: no special build behavior.

## `sources/bpf-next/drivers/gpib/cb7210/cb7210.c`
Purpose: GPIB driver for CB7210.2/CBI488.2-based boards, providing NEC7210-compatible baseline operations plus FIFO-accelerated read/write paths and support for PCI, ISA, and PCMCIA transports.

Important symbols: accelerated paths are `cb7210_accel_read()` / `_write()` built on `fifo_read()` / `fifo_write()` and high-speed register helpers `input_fifo_enable()` / `output_fifo_enable()`. Interrupt handling splits board-specific interrupt entry (`cb_pci_interrupt()`, `cb7210_interrupt()`) from common logic in `cb7210_internal_interrupt()`, which interprets NEC7210 and FIFO status bits. Multiple `gpib_interface` instances are registered for PCI/ISA/PCMCIA and accel/unaccel variants, all delegating most protocol operations to embedded `nec7210_priv` helpers.

Dependencies/integration: depends on `nec7210.h`, `gpibP.h`, bridge-chip helpers for AMCC/Quancom, PCI/ISA/PCMCIA subsystems, and the GPIB pseudo-IRQ facility. `cb7210_init_module()` registers both PCI and GPIB drivers, and optionally a PCMCIA driver.

Risks/study notes: attach/cleanup paths are intricate because each bus flavor owns different resources. FIFO acceleration is disabled for EOS mode or small transfers, and it relies on paired-byte FIFO semantics (`cb7210_fifo_width == 2`). The file contains old-style mixed subsystem glue; studying which interface variant a board actually uses is important before following the attach path.

## `sources/bpf-next/drivers/gpib/cb7210/cb7210.h`
Purpose: private definitions for the CB7210-based GPIB driver family.

Important symbols: `struct cb7210_priv` embeds `nec7210_priv` plus PCI/device-specific resources and FIFO state flags. Header defines board IDs, FIFO sizes, register offsets/pages, high-speed mode/status bitfields, helper accessors (`cb7210_paged_read_byte()`, `cb7210_write_byte()`, `irq_bits()`), and extra AUX commands like `AUX_RTL2`, `AUX_LO_SPEED`, and `AUX_HI_SPEED`.

Dependencies/integration: consumed by `cb7210.c`; layered on `nec7210.h`, `gpibP.h`, and `amccs5933.h`.

Risks/study notes: paged-register access requires the register-page spinlock, but plain HS register helpers intentionally skip locking for register numbers `>= 8`. IRQ encoding is board-specific; invalid IRQs map to zero.

## `sources/bpf-next/drivers/gpib/cec/Makefile`
Purpose: build file for the CEC PCI GPIB driver.

Important symbols/configuration: `obj-$(CONFIG_GPIB_CEC_PCI) += cec_gpib.o`.

Dependencies/integration: enabled via `CONFIG_GPIB_CEC_PCI`; relies on the shared NEC7210 helper stack elsewhere in the subsystem.

Risks/study notes: only build plumbing is visible here.

## `sources/bpf-next/drivers/gpib/cec/cec.h`
Purpose: private header for the CEC PCI GPIB driver.

Important symbols: `struct cec_priv` embeds `nec7210_priv`, tracks the `pci_dev`, PLX9052 I/O base, and IRQ; `cec_reg_offset` defines one-byte spacing between consecutive NEC7210 registers.

Dependencies/integration: depends on `nec7210.h`, `gpibP.h`, and `plx9050.h`, indicating this driver is another NEC7210-based implementation behind a PLX bridge.

Risks/study notes: only structure/layout information is visible; attach/reset/interrupt logic is outside the provided subset.
