## `sources/bpf-next/drivers/platform/mips/cpu_hwmon.c`
- Purpose: Loongson CPU temperature hwmon driver plus a simple thermal shutdown watchdog.
- Key symbols: `loongson3_cpu_temp()` reads either CSR temperature (`LOONGSON_CSR_CPUTEMP`) or legacy `LOONGSON_CHIPTEMP(cpu)` and converts based on PRID revision; sysfs attrs `temp[1-4]_{input,label}` are gated by `nr_packages`; `CPU_THERMAL_THRESHOLD` is fixed at `90000` mC.
- Dependencies: Loongson platform headers (`loongson.h`, `boot_param.h`, `loongson_hwmon.h`, `loongson_regs.h`), hwmon core, delayed work, reboot/poweroff path.
- Integration role: `loongson_hwmon_init()` computes package count from `loongson_sysconf`, registers a hwmon device, and starts a 5-second periodic thermal check after an initial 20-second delay.
- Risks/study notes: temperature conversion is revision-specific and partly heuristic; only one sensor is exported per package by design; no hysteresis or rate limiting before `orderly_poweroff(true)`.

## `sources/bpf-next/drivers/platform/mips/ls2k-reset.c`
- Purpose: Early reset/poweroff support for Loongson-2K1000 PM registers.
- Key symbols: `ls2k_restart()` writes `RST_CNT`; `ls2k_poweroff()` clears `PM1_STS` then programs `PM1_CNT` with sleep-enable/soft-off bits.
- Dependencies: device tree lookup for `"loongson,ls2k-pm"`, `of_iomap()`, global reboot hooks `_machine_restart` and `pm_power_off`.
- Integration role: `arch_initcall(ls2k_reset_init)` wires board-specific MMIO-backed power control into generic kernel restart/shutdown paths.
- Risks/study notes: `base` is global singleton state; no unmap/remove path because it is initcall-style setup; failure leaves platform on default reboot/poweroff handlers.

## `sources/bpf-next/drivers/platform/mips/rs780e-acpi.c`
- Purpose: Programs ACPI/SCI-related PM I/O routing for a Loongson RS780E southbridge-style device.
- Key symbols: indexed PM access helpers (`pm_iowrite`, `pm_ioread`, `pm2_*`), `acpi_registers_setup()`, `acpi_hw_clear_status()`.
- Dependencies: raw port I/O (`inb/outb/inw/outw/inl/outl`), OF/platform resources, requested I/O region from DT-compatible `"loongson,rs780e-acpi"`.
- Integration role: platform probe allocates the ACPI I/O window, sets decode bases/status routing, enables SCI generation, and configures GPM pins/events.
- Risks/study notes: setup is heavily magic-number based; no remove path or region release because the driver is built-in via `builtin_platform_driver`; correctness depends on board wiring matching the programmed GPM assumptions.

## `sources/bpf-next/drivers/platform/olpc/Kconfig`
- Purpose: Kconfig surface for OLPC XO 1.75 embedded-controller support.
- Key symbols/config: `OLPC_EC` is an internal bool selecting `REGULATOR`; `OLPC_XO175` gates the platform menu; `OLPC_XO175_EC` is the actual tristate driver and depends on `SPI_SLAVE`, `INPUT`, `POWER_SUPPLY`.
- Dependencies: architecture gate is `ARCH_MMP || COMPILE_TEST`.
- Integration role: separates generic EC core enablement from XO-1.75 transport-specific support.
- Study notes: `OLPC_XO175_EC` selecting `OLPC_EC` explains why the generic core object is always built alongside the transport driver.

## `sources/bpf-next/drivers/platform/olpc/Makefile`
- Purpose: Object wiring for OLPC platform drivers.
- Key symbols/config: `olpc-ec.o` under `CONFIG_OLPC_EC`; `olpc-xo175-ec.o` under `CONFIG_OLPC_XO175_EC`.
- Integration role: mirrors the Kconfig split between generic EC logic and XO-1.75 SPI transport.
- Study notes: transport-specific code does not replace the generic core; both objects are expected together for XO-1.75.

## `sources/bpf-next/drivers/platform/olpc/olpc-ec.c`
- Purpose: Generic OLPC EC framework that serializes EC commands, exposes helper APIs, manages suspend coordination, and registers a DCON regulator/debugfs.
- Key symbols: global singleton registration via `olpc_ec_driver_register()`; command path `olpc_ec_cmd()` -> queue -> `olpc_ec_worker()` -> transport `ec_driver->ec_cmd`; wakeup helpers `olpc_ec_wakeup_{set,clear}`, `olpc_ec_mask_write()`, `olpc_ec_sci_query()`.
- Dependencies: platform driver `"olpc-ec"`, regulator API, debugfs, exported `<linux/olpc-ec.h>` command constants, transport callbacks supplied by another driver.
- Integration role: transport drivers register `struct olpc_ec_driver`; this module instantiates runtime state, probes EC firmware revision, exports synchronous command helpers to other kernel users, and hooks suspend/resume PM ops.
- Risks: heavy reliance on global singletons (`ec_driver`, `ec_priv`); `olpc_ec_cmd()` waits indefinitely for completion and assumes transport handles timeouts; suspend races are partially mitigated by `ec->suspended` but not by draining queued work.
- Study notes: version `>= 0x5f` flips SCI mask/query ABI from 8-bit to big-endian 16-bit; debugfs `cmd` file is effectively a raw EC command injector.

## `sources/bpf-next/drivers/platform/olpc/olpc-xo175-ec.c`
- Purpose: XO-1.75-specific EC transport over SPI, plus event handling for power/battery/input and system poweroff.
- Key symbols: command whitelist table `olpc_xo175_ec_cmds`; SPI state machine driven by `olpc_xo175_ec_complete()` and channel enum `ec_chan_t`; transport callback `olpc_xo175_ec_cmd()` implementing command submission/response assembly with timeout.
- Dependencies: SPI target mode, GPIO `"cmd"`, input subsystem for `KEY_POWER`, power-supply notifications, generic OLPC EC core via `olpc_ec_driver_register()`.
- Integration role: registers the transport, starts background packet reads, creates the generic `"olpc-ec"` platform device, enables EC event mask, and optionally installs `pm_power_off`.
- Risks: protocol is interrupt/state-machine heavy and uses global singleton `olpc_ec`; poweroff loops forever sending `CMD_POWER_OFF`; unknown commands are permitted through if caller-provided response length fits, so whitelist is advisory for validation rather than hard enforcement.
- Study notes: suspend path sends `CMD_SUSPEND_HINT` then blocks further EC commands with `priv->suspended`; event channel maps directly into `power_supply_changed()`, wakeup, and synthetic power-button input events.

## `sources/bpf-next/drivers/platform/raspberrypi/Kconfig`
- Purpose: Top-level Kconfig for Raspberry Pi VideoCore/VCHIQ platform support.
- Key symbols/config: `BCM_VIDEOCORE` gates the stack and depends on OF plus firmware support; `BCM2835_VCHIQ` enables the VCHIQ transport and implies `VCHIQ_CDEV`; nested `VCHIQ_CDEV` enables the userspace character device.
- Dependencies: `HAS_DMA`; optionally `RASPBERRYPI_FIRMWARE`.
- Integration role: controls whether the core bus/transport, char device, and MMAL subdirectory are compiled.
- Study notes: `source "drivers/platform/raspberrypi/vchiq-mmal/Kconfig"` makes MMAL an additive layer on top of VCHIQ.

## `sources/bpf-next/drivers/platform/raspberrypi/Makefile`
- Purpose: Build rules for VCHIQ core and optional MMAL layer.
- Key symbols/config: `vchiq.o` is a composite of `vchiq_core`, `vchiq_arm`, `vchiq_bus`, `vchiq_debugfs`, plus `vchiq_dev` only if `CONFIG_VCHIQ_CDEV`; `vchiq-mmal/` is built under `CONFIG_BCM2835_VCHIQ_MMAL`.
- Integration role: shows the layering: core protocol, ARM/platform glue, bus, debugfs, optional userspace ABI, then MMAL service.
- Study notes: char-device support is cleanly separable from in-kernel VCHIQ consumers.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_arm.c`
- Purpose: ARM-side/platform-facing VCHIQ management: DMA slot allocation, firmware bootstrap, IRQ handling, instance lifecycle, completion routing, bulk transfer wrappers, and keepalive/use-count logic.
- Key symbols: `vchiq_platform_init()`, `vchiq_initialise()/shutdown()/connect()`, `service_callback()`, `vchiq_blocking_bulk_transfer()`, `vchiq_use_internal()/release_internal()`, keepalive thread `vchiq_keepalive_thread_func()`.
- Dependencies: Raspberry Pi firmware mailbox property `RPI_FIRMWARE_VCHIQ_INIT`, platform IRQ/MMIO resources, core helpers from `vchiq_core.h`, custom bus/debugfs/cdev layers.
- Integration role: bridges platform resources and firmware into the generic VCHIQ core state, exposes exported APIs used by char-device and bus clients, and registers a synthetic `bcm2835-audio` VCHIQ child device.
- Risks: deferred callback array has a fixed `VCHIQ_DRV_MAX_CALLBACKS`; bulk waiter reuse path explicitly notes a suspect pointer-vs-DMA comparison; keepalive thread exists even though comment says Raspberry Pi does not use the feature.
- Study notes: `vchiq_platform_info` currently matters mainly for cache-line size, which feeds fragment handling in bulk RX; `vchiq_add_connected_callback()` is the hook for non-discoverable child services that must wait until core connection.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_bus.c`
- Purpose: Custom `bus_type` and device/driver registration for VCHIQ child devices.
- Key symbols: `vchiq_bus_type`, `vchiq_device_register()/unregister()`, `vchiq_driver_register()/unregister()`.
- Dependencies: generic device model, DMA configuration via `of_dma_configure()`, VCHIQ-specific wrappers from exported headers.
- Integration role: allows VCHIQ-exposed services such as `"bcm2835-audio"` to bind like normal kernel devices even though firmware services are not self-describing.
- Risks/study notes: matching is simple name equality (`dev_name == drv->name`); no discovery protocol exists here, so parent code must create child devices explicitly.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_core.c`
- Purpose: Core VCHIQ protocol engine: slot/shared-memory transport, connection handshake, service lifecycle, control/data message queues, bulk DMA/pagelist handling, remote-event signaling, pause/resume, and state/debug dumping.
- Key symbols: protocol message IDs/macros (`VCHIQ_MSG_*`, `MAKE_*`), service lookup/refcount helpers, `queue_message()/queue_message_sync()`, `parse_message()/parse_rx_slots()`, thread funcs `slot_handler_func`, `recycle_func`, `sync_func`, service lifecycle functions `vchiq_add_service_internal`, `vchiq_open_service_internal`, `vchiq_close_service_internal`, bulk paths `vchiq_bulk_xfer_*`.
- Dependencies: `struct vchiq_state` shared-memory layout from public headers, DMA APIs, pinned user pages, kernel threads/completions/RCU, platform callbacks from `vchiq_arm.c`.
- Integration role: this is the protocol/transport heart used by both kernel clients and the optional userspace cdev; everything else layers on top of its state machine and exported functions.
- Risks: concurrency is intricate across mutexes, spinlocks, completions, RCU, and shared-memory barriers; many paths translate interrupted waits into retryable `-EAGAIN`; pagelist/fragment handling is ABI-sensitive and cache-line dependent; malformed slot contents trigger warnings but parsing continues in places.
- Study notes: important invariants are slot size/power-of-two static assertions, service handle composition with `handle_seq`, and the claimed-message mechanism (`VCHIQ_MSGID_CLAIMED`) that couples message lifetime to slot recycling.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_debugfs.c`
- Purpose: Debugfs surface for global VCHIQ state and per-instance knobs.
- Key symbols: global dirs `vchiq` and `clients`; files `state`, per-PID `use_count`, `trace`; writable `trace` toggles per-instance tracing.
- Dependencies: `CONFIG_DEBUG_FS`, seq_file helpers, exported VCHIQ introspection functions.
- Integration role: created during VCHIQ probe and when individual userspace instances open the char device.
- Risks/study notes: single global debugfs root means only one active VCHIQ hierarchy is assumed; without `CONFIG_DEBUG_FS` the functions become no-ops.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_dev.c`
- Purpose: Userspace character-device ABI implementation for `/dev/vchiq`, including ioctl dispatch, per-open instance management, compat handling, and message/bulk marshaling.
- Key symbols: `vchiq_ioctl()`, compat helpers for 32-bit userspace, `vchiq_open()/release()`, per-ioctl helpers such as `vchiq_ioc_create_service`, `vchiq_ioc_queue_message`, `vchiq_ioc_await_completion`, `vchiq_irq_queue_bulk_tx_rx`.
- Dependencies: miscdevice registration, public ioctl ABI in `vchiq_ioctl.h`, core exported functions, debugfs instance hooks.
- Integration role: maps userspace requests onto core VCHIQ services and completion queues; also owns cleanup when a process exits with active services/bulks.
- Risks: many errno remaps (`-EINVAL` to `-EIO`, `-EAGAIN` to `-EINTR`) are ABI-significant; completion/message queue handling is complex and sensitive to interruption; release path force-terminates services and manually drains queued completions/messages.
- Study notes: compat support duplicates several structs to preserve 32-bit ABI layout; `instance->use_close_delivered` changes close semantics based on library version negotiation.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_ioctl.h`
- Purpose: Userspace ioctl ABI and structure definitions for the VCHIQ character device.
- Key symbols: `VCHIQ_IOC_MAGIC`, handle sentinel `VCHIQ_INVALID_HANDLE`, ioctl payload structs for service creation, message queueing, bulk transfer, completion dequeue, config query, service options.
- Dependencies: public `<linux/raspberrypi/vchiq.h>` types such as `enum vchiq_reason`, `struct vchiq_header`, `enum vchiq_bulk_mode`, `struct vchiq_config`.
- Integration role: shared contract between userspace libraries/tools and `vchiq_dev.c`.
- Risks/study notes: pointer-bearing structs make native vs compat layout important; the ioctl numbers and field ordering are ABI-stable and must stay synchronized with compat translations.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/Kconfig`
- Purpose: Config entry for the MMAL-over-VCHIQ service layer.
- Key symbols/config: `BCM2835_VCHIQ_MMAL` depends on `BCM2835_VCHIQ`.
- Integration role: enables the V4L2/MMAL bridge module built in the subdirectory.
- Study notes: help text frames this as the users of “majority of the multimedia services on VideoCore,” so it is a protocol/service layer, not the transport itself.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/Makefile`
- Purpose: Build rule for the MMAL VCHIQ object.
- Key symbols/config: `bcm2835-mmal-vchiq-objs := mmal-vchiq.o`; final target under `CONFIG_BCM2835_VCHIQ_MMAL`.
- Integration role: compiles the MMAL service implementation as a separate module/object layered on VCHIQ.
- Study notes: only one source object is shown here; protocol structure headers live alongside it.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-common.h`
- Purpose: Common MMAL-side helper definitions used by the BCM2835 MMAL driver.
- Key symbols: `MMAL_FOURCC`, `MMAL_MAGIC`, `MMAL_TIME_UNKNOWN`; data structures `mmal_fmt`, `mmal_buffer`, `mmal_colourfx`.
- Dependencies: V4L2/videobuf2 types are embedded (`struct vb2_v4l2_buffer`), so layout matters for the driver’s internal buffer handling.
- Integration role: provides core format/buffer metadata shared by the MMAL implementation.
- Risks/study notes: `struct mmal_buffer` requires `vb` first, which is a layout constraint for container casting; `mmal_fmt` captures both V4L2-facing and MMAL-facing format identity.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-encodings.h`
- Purpose: Central list of MMAL FourCC encoding and color-space constants.
- Key symbols: video codecs (`MMAL_ENCODING_H264`, `...JPEG`, `...OPAQUE`), raw pixel formats, audio PCM encodings, H264 variants, color-space FourCCs.
- Dependencies: relies on `MMAL_FOURCC` macro from `mmal-common.h`.
- Integration role: these values are protocol identifiers shared between kernel MMAL code and VideoCore-side MMAL services.
- Risks/study notes: these constants are ABI/protocol relevant; changing them would break firmware communication rather than just local code.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-common.h`
- Purpose: Basic MMAL message-layer enums and shared structs.
- Key symbols: `enum mmal_msg_status` enumerating protocol status codes; `struct mmal_rect`.
- Integration role: foundational wire-format pieces reused by more specific MMAL message headers.
- Study notes: status names mirror errno-like semantics but are protocol-local enums, not Linux errno values.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-format.h`
- Purpose: MMAL elementary-stream format structure definitions, including host-local and remote/wire representations.
- Key symbols: `mmal_audio_format`, `mmal_video_format`, `mmal_subpicture_format`, union `mmal_es_specific_format`, local `struct mmal_es_format_local`, remote `struct mmal_es_format`.
- Dependencies: `struct s32_fract` and `mmal_rect`; remote form replaces pointers with `u32` handles/offsets.
- Integration role: defines the ABI boundary for encoding/port format negotiation with VideoCore MMAL components.
- Risks/study notes: the local-vs-remote split is the key detail here; pointer fields in local form become 32-bit protocol fields in remote form, so structure confusion would be fatal.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg-port.h`
- Purpose: MMAL port-type enums, capability flags, and the remote-facing `struct mmal_port`.
- Key symbols: `enum mmal_port_type`, capability bits such as `MMAL_PORT_CAPABILITY_PASSTHROUGH`, and fields for buffer counts/sizes, format, component, userdata.
- Integration role: represents MMAL component port metadata/configuration exchanged over the protocol.
- Risks/study notes: comments explicitly distinguish read-only informational fields from writable client-settable fields (`buffer_num`, `buffer_size`, `userdata`), which matters when reviewing message construction.
