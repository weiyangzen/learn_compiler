## `sources/bpf-next/include/linux/iio/events.h`
Purpose: packs Industrial I/O event metadata into a stable 64-bit event code for kernel/userspace exchange.  
Important symbols: `_IIO_EVENT_CODE()` is the bit-layout primitive; `IIO_MOD_EVENT_CODE()`, `IIO_UNMOD_EVENT_CODE()`, and `IIO_DIFF_EVENT_CODE()` are the intended driver-facing constructors.  
Dependencies/integration: depends on `linux/iio/types.h` and UAPI `linux/iio/events.h`; used by drivers when pushing events through the IIO core.  
Risks/study notes: the encoding mixes `type`, `diff`, `direction`, `modifier`, `chan_type`, and channel IDs into fixed bit positions, so any misuse of differential vs non-differential arguments silently produces wrong userspace-visible IDs.

## `sources/bpf-next/include/linux/iio/frequency/ad9523.h`
Purpose: board/platform description header for the AD9523 low-jitter clock generator driver.  
Important symbols: enums model output driver modes, reference selection, PLL loop-filter components; `struct ad9523_channel_spec` describes per-output settings; `struct ad9523_platform_data` carries full probe-time chip configuration including PLL1/PLL2, reference routing, and output channels.  
Dependencies/integration: consumed by platform-data based AD9523 driver setups; `name[SPI_NAME_SIZE]` ties it to SPI device naming conventions.  
Risks/study notes: this is ABI-like configuration data, so bad enum/value combinations can misprogram clocks; comments document valid ranges, but the header itself does not enforce them.

## `sources/bpf-next/include/linux/iio/frequency/adf4350.h`
Purpose: register/bitfield definitions plus platform data for ADF4350/ADF4351 SPI PLL synthesizers.  
Important symbols: `ADF4350_REG{0..5}` and the many `ADF4350_REGx_*` macros encode register fields; frequency/spec macros define chip limits; `struct adf4350_platform_data` carries clocking defaults and user register overrides.  
Dependencies/integration: intended for the SPI PLL driver to translate requested frequencies into register words and optional platform presets.  
Risks/study notes: macros assume caller-side range discipline; charge-pump and divider macros will happily encode out-of-range values, so correctness depends on driver validation against the published min/max constants.

## `sources/bpf-next/include/linux/iio/gyro/itg3200.h`
Purpose: shared register definitions and per-device state for the ITG3200 gyroscope driver.  
Important symbols: register address macros cover sample rate, DLPF, IRQ, sensor outputs, and power management; `struct itg3200` stores I2C client, trigger, mount matrix, and mutex; `enum ITG3200_SCAN_INDEX` defines buffer ordering; helper prototypes expose 8-bit register I/O and optional buffered-trigger setup.  
Dependencies/integration: depends on core IIO types via `linux/iio/iio.h`; buffer/trigger helpers are gated by `CONFIG_IIO_BUFFER`.  
Risks/study notes: the header mixes raw register constants with trigger/buffer API surface, so driver readers should distinguish device protocol from IIO plumbing; non-buffer builds turn trigger/buffer hooks into no-ops, which changes behavior substantially.

## `sources/bpf-next/include/linux/iio/hw-consumer.h`
Purpose: declares the in-kernel “hardware consumer” API for IIO producers.  
Important symbols: opaque `struct iio_hw_consumer` plus alloc/free, devm alloc, enable, and disable functions.  
Dependencies/integration: used by kernel consumers that need to activate sensor hardware via IIO without going through userspace-facing interfaces.  
Risks/study notes: the header is intentionally opaque, so lifetime and enable/disable sequencing must be learned from implementation or users; this file only exposes the minimal contract.

## `sources/bpf-next/include/linux/iio/iio-gts-helper.h`
Purpose: helper API for gain/time/scale conversions, mainly for light sensors where hardware gain and integration time jointly determine scale.  
Important symbols: `struct iio_gain_sel_pair`, `struct iio_itime_sel_mul`, and `struct iio_gts` model lookup tables and derived scale tables; inline find/validate helpers map between selectors, gains, and times; many exported functions derive scales and compatible settings.  
Dependencies/integration: depends on `linux/types.h` and `struct device`; intended to be initialized with `devm_iio_init_iio_gts()` and then reused by sensor drivers’ `read_raw`/`write_raw`/`read_avail` paths.  
Risks/study notes: selector/gain/time tables are assumed internally consistent; negative values are reserved for errors, and some helpers return `-EINVAL`, so callers must not conflate valid zero/positive settings with error codes.

## `sources/bpf-next/include/linux/iio/iio-opaque.h`
Purpose: exposes the IIO core’s private wrapper around `struct iio_dev`.  
Important symbols: `struct iio_dev_opaque` embeds the public `iio_dev` and adds internal mode/state locks, event/buffer bookkeeping, sysfs groups, chrdev, timestamp clock, debugfs state, and bounce-buffer storage; `to_iio_dev_opaque()` unwraps from public to private.  
Dependencies/integration: tightly coupled to the IIO core implementation, not normal drivers; it relies on many core types like buffers, event interfaces, ioctl handlers, and debugfs.  
Risks/study notes: field comments are valuable for understanding core behavior boundaries; this is effectively internal ABI, so changes here ripple across IIO core internals and debug/buffer/event subsystems.

## `sources/bpf-next/include/linux/iio/iio.h`
Purpose: primary kernel-internal IIO core API and data model.  
Important symbols: channel metadata (`struct iio_chan_spec`, `struct iio_scan_type`, `struct iio_event_spec`, `struct iio_chan_spec_ext_info`, `struct iio_enum`), device callback table (`struct iio_info`), buffer hooks (`struct iio_buffer_setup_ops`), device object (`struct iio_dev`), registration helpers, mode-claim helpers, mount-matrix helpers, timestamp/buffer declaration macros, ACPI helpers, and unit-conversion macros.  
Dependencies/integration: central nexus for IIO drivers, triggers, buffers, sysfs, event delivery, and clock/timestamp handling; includes `cleanup.h` to provide guard/ACQUIRE locking patterns.  
Risks/study notes: many invariants are documented only in comments, especially around operating modes, scan types, and direct-vs-buffer locking; misuse of `info_mask*`, `scan_index`, or `ext_scan_type` support can break sysfs ABI or buffer layout.

## `sources/bpf-next/include/linux/iio/imu/adis.h`
Purpose: common support library interface for ADIS16xxx-family SPI IMU drivers.  
Important symbols: `struct adis_data` describes chip-specific registers, delays, burst mode, IRQ behavior, and status decoding; `struct adis_ops` abstracts read/write/reset; `struct adis` holds runtime SPI state, lock, transfers, paging state, and DMA-safe buffers; many inline locked/unlocked register accessors and channel-definition macros (`ADIS_*_CHAN`).  
Dependencies/integration: depends on SPI, interrupt, and IIO core headers; buffer/trigger helpers are conditionally exported under `CONFIG_IIO_ADIS_LIB_BUFFER`, debugfs access under `CONFIG_DEBUG_FS`.  
Risks/study notes: this header encodes the library’s locking model very explicitly: `__adis_*` helpers are unlocked, public wrappers take `state_lock`; mixing them incorrectly is the main correctness hazard.

## `sources/bpf-next/include/linux/iio/kfifo_buf.h`
Purpose: API for attaching a software kfifo-backed IIO buffer to a device.  
Important symbols: `iio_kfifo_allocate/free()` and `devm_iio_kfifo_buffer_setup_ext()` with a convenience macro.  
Dependencies/integration: consumed by IIO drivers that want non-triggered or simple buffered capture through the common kfifo implementation.  
Risks/study notes: this is thin glue; buffer attributes and setup ops are customizable, so behavior depends heavily on caller-supplied callbacks rather than anything in the header.

## `sources/bpf-next/include/linux/iio/machine.h`
Purpose: defines static board-file mappings between IIO provider channels and in-kernel consumers.  
Important symbols: `struct iio_map` and `IIO_MAP()` macro.  
Dependencies/integration: provider channel labels match `iio_chan_spec.datasheet_name`; consumer matching uses device and channel strings.  
Risks/study notes: mapping is string-based, so naming drift between provider datasheet names and board data breaks consumers without compile-time protection.

## `sources/bpf-next/include/linux/iio/sw_device.h`
Purpose: configfs-facing interface for software-backed IIO devices.  
Important symbols: `struct iio_sw_device_type`, `struct iio_sw_device`, `struct iio_sw_device_ops`, registration/unregistration APIs, create/destroy helpers, and `module_iio_sw_device_driver()`.  
Dependencies/integration: integrates IIO devices with configfs for runtime-instantiated software devices; guarded configfs initialization helper no-ops if configfs is disabled.  
Risks/study notes: probe/remove operate on configfs-created instances rather than hardware enumeration, so lifecycle differs from normal bus drivers.

## `sources/bpf-next/include/linux/iio/sw_trigger.h`
Purpose: configfs-facing interface for software IIO triggers.  
Important symbols: `struct iio_sw_trigger_type`, `struct iio_sw_trigger`, `struct iio_sw_trigger_ops`, registration APIs, create/destroy helpers, and `module_iio_sw_trigger_driver()`.  
Dependencies/integration: parallels `sw_device.h` but for trigger objects; integrates with the IIO trigger subsystem and configfs.  
Risks/study notes: same lifecycle caveat as software devices; the trigger object wraps an actual `struct iio_trigger`, so correct separation between trigger core state and configfs container matters.

## `sources/bpf-next/include/linux/iio/sysfs.h`
Purpose: sysfs attribute helpers for IIO devices and buffers.  
Important symbols: `struct iio_dev_attr`, `struct iio_const_attr`, conversion helpers, generic attribute-construction macros (`IIO_ATTR*`, `IIO_DEVICE_ATTR*`, `IIO_CONST_ATTR*`), and common standardized attributes like sampling frequency and integration time availability.  
Dependencies/integration: used by drivers and core code to build sysfs-visible attributes with optional channel/buffer context.  
Risks/study notes: many macros encode old sysfs permission constants like `S_IRUGO`; readers should treat this as legacy kernel sysfs plumbing, not modern standalone API design.

## `sources/bpf-next/include/linux/iio/timer/stm32-lptim-trigger.h`
Purpose: names and identification hook for STM32 low-power timer based IIO triggers.  
Important symbols: string constants for exported trigger names (`LPTIM*_OUT`, `CH*`) and `is_stm32_lptim_trigger()`.  
Dependencies/integration: used by consumers that need to recognize or request STM32 LPTIM triggers; depends on `iio.h` and `trigger.h`.  
Risks/study notes: when the provider is configured but not linked, the fallback emits a one-time warning and returns false, so callers should not assume link-time availability from Kconfig alone.

## `sources/bpf-next/include/linux/iio/timer/stm32-timer-trigger.h`
Purpose: names and identification hook for STM32 general timer based IIO triggers.  
Important symbols: many `TIM*_TRGO/TRGO2/CH*` name constants and `is_stm32_timer_trigger()`.  
Dependencies/integration: lets STM32 consumers refer to trigger names without duplicating strings; trigger detection is conditional on `CONFIG_IIO_STM32_TIMER_TRIGGER`.  
Risks/study notes: mostly string ABI; any naming mismatch with provider registration breaks DT/userspace references.

## `sources/bpf-next/include/linux/iio/trigger.h`
Purpose: core IIO trigger provider API.  
Important symbols: `struct iio_trigger_ops`, `struct iio_trigger`, reference helpers, registration/unregistration APIs, immutable trigger assignment, trigger polling helpers, allocation helpers, and self-trigger validation helpers.  
Dependencies/integration: enabled under `CONFIG_IIO_TRIGGER`; trigger objects bridge providers and consumer poll functions, including virtual sub-IRQs for multiple consumers.  
Risks/study notes: the per-trigger IRQ pool and `attached_own_device` flag are central to non-obvious behavior; disabled builds leave only forward declarations, so consumers need config-aware guards.

## `sources/bpf-next/include/linux/iio/trigger_consumer.h`
Purpose: consumer-side API for attaching poll handlers to IIO triggers.  
Important symbols: `struct iio_poll_func`, `iio_alloc_pollfunc()`, `iio_pollfunc_store_time()`, `iio_trigger_notify_done()`.  
Dependencies/integration: used by buffered/event-driven IIO drivers; poll funcs combine top-half time capture and threaded data acquisition.  
Risks/study notes: callbacks run in IRQ context constraints dictated by `type`; timestamp capture in `iio_poll_func.timestamp` is a key detail for low-latency sampling.

## `sources/bpf-next/include/linux/iio/triggered_buffer.h`
Purpose: helper API for setting up IIO triggered buffers.  
Important symbols: `iio_triggered_buffer_setup_ext()`, cleanup, and devm wrappers; setup includes handler pair, buffer direction, buffer ops, and optional attributes.  
Dependencies/integration: sits between IIO devices, triggers, and buffer core; standard way to wire trigger-driven sampling.  
Risks/study notes: direction defaults to input via macro, but the `_ext` form exposes output use too; drivers must align channel scan layout with handler-produced samples.

## `sources/bpf-next/include/linux/iio/triggered_event.h`
Purpose: helper API for trigger-driven IIO event devices rather than sample buffers.  
Important symbols: `iio_triggered_event_setup()` and cleanup.  
Dependencies/integration: niche path for event-only hardware that still wants trigger core infrastructure.  
Risks/study notes: very small surface; semantics depend on IIO event mode described in `iio.h`.

## `sources/bpf-next/include/linux/iio/types.h`
Purpose: kernel-side IIO type enums and value-format conventions layered on top of UAPI types.  
Important symbols: `enum iio_event_info`, `IIO_VAL_*` return-format constants, `enum iio_available_type`, `enum iio_chan_info_enum`.  
Dependencies/integration: ubiquitous across IIO driver callbacks and sysfs/event code.  
Risks/study notes: these enums are effectively shared protocol between drivers and core; `read_raw`/`read_avail` implementations must return the matching `IIO_VAL_*`/`IIO_AVAIL_*` codes precisely.

## `sources/bpf-next/include/linux/ima.h`
Purpose: exported interface for Integrity Measurement Architecture services.  
Important symbols: hash helpers, critical-data measurement, kexec integration hooks, boot-parameter appraisal parsing, and policy/appraisal capability queries.  
Dependencies/integration: heavily Kconfig-gated (`CONFIG_IMA*`, `CONFIG_HAVE_IMA_KEXEC`, trusted keyring, secure boot); fallback stubs return `-EOPNOTSUPP`, `-ENOENT`, false, or no-op.  
Risks/study notes: callers must treat these APIs as optional features and handle stub behavior cleanly; the header mixes measurement, appraisal, and kexec concerns.

## `sources/bpf-next/include/linux/imx-media.h`
Purpose: small shared header for i.MX media-specific V4L2 private event/control IDs.  
Important symbols: `V4L2_EVENT_IMX_*` private event space and `enum imx_ctrl_id` for frame-interval monitor controls.  
Dependencies/integration: relies on V4L2 control/event constant namespaces from included headers elsewhere; used by i.MX media drivers/subdevs.  
Risks/study notes: this is namespace allocation more than logic; compatibility depends on preserving numeric IDs.

## `sources/bpf-next/include/linux/in.h`
Purpose: kernel-side IPv4 helpers layered on top of UAPI `in.h`.  
Important symbols: `proto_ports_offset()` and a set of inline address classifiers for loopback, multicast, private ranges, link-local, test nets, etc.  
Dependencies/integration: used across networking code for fast classification of `__be32` IPv4 addresses.  
Risks/study notes: helpers operate on network-byte-order addresses and use `htonl()` masks, so callers must not pass host-order values.

## `sources/bpf-next/include/linux/in6.h`
Purpose: kernel-side IPv6 helpers and well-known constant declarations layered on top of UAPI `in6.h`.  
Important symbols: `struct sockaddr_inet` and extern/initializer pairs for wildcard, loopback, and multicast special addresses.  
Dependencies/integration: shared across networking subsystems that need compile-time initializers or common address symbols.  
Risks/study notes: comment explicitly warns that constants are in network byte order, unlike IPv4 equivalents.

## `sources/bpf-next/include/linux/indirect_call_wrapper.h`
Purpose: retpoline-aware wrappers that optimize indirect calls when a small set of direct targets is known.  
Important symbols: `INDIRECT_CALL_{1..4}`, `INDIRECT_CALL_INET`, `INDIRECT_CALLABLE_*`, and export helpers.  
Dependencies/integration: behavior changes with `CONFIG_MITIGATION_RETPOLINE`, `CONFIG_INET`, and `CONFIG_IPV6`; used in hot paths to reduce indirect-call overhead.  
Risks/study notes: function ordering in macros matters for branch prediction and fast-path selection; fallback semantics differ depending on config.

## `sources/bpf-next/include/linux/inet.h`
Purpose: generic kernel inet parsing/formatting support declarations.  
Important symbols: `INET_ADDRSTRLEN`, `INET6_ADDRSTRLEN`, IPv4/IPv6 text parsers, scoped `inet_pton_with_scope()`, and `inet_addr_is_any()`.  
Dependencies/integration: bridges socket address parsing with network namespaces.  
Risks/study notes: this is API-only; scoped parsing semantics likely depend on namespace/device resolution not visible here.

## `sources/bpf-next/include/linux/inet_diag.h`
Purpose: internal inet_diag netlink diagnostics interface for socket introspection and destruction.  
Important symbols: `struct inet_diag_handler`, `struct inet_diag_dump_data`, helpers to fill diagnostic messages, attribute-size calculator, and register/unregister functions.  
Dependencies/integration: ties together netlink callbacks, socket structures, optional BPF storage diagnostics, cgroup data, and protocol-specific handlers.  
Risks/study notes: handler contracts are low-level and netlink-facing; optional fields under `CONFIG_SOCK_CGROUP_DATA` and IPv6 change message sizing and filtering behavior.

## `sources/bpf-next/include/linux/inetdevice.h`
Purpose: core kernel definitions for IPv4 per-interface state and configuration.  
Important symbols: `struct ipv4_devconf`, `struct in_device`, `struct in_ifaddr`, many config accessor macros (`IN_DEV_*`), notifier registration, address lookup helpers, refcount helpers, and mask utilities.  
Dependencies/integration: deep integration with netdevices, RCU, rtnetlink, multicast management, ARP params, timers, sysctls, and per-net defaults.  
Risks/study notes: concurrency model is central here: some accessors require RCU or RTNL, refcount rules are explicit, and many macros combine per-device and per-net settings in nontrivial ways.

## `sources/bpf-next/include/linux/init.h`
Purpose: core kernel initialization annotation and initcall framework header.  
Important symbols: section annotations (`__init`, `__exit`, `__meminit`, `__ref*`), initcall types and declarations, initcall registration macros across boot phases, `__setup`/`early_param` boot-arg plumbing, and `THIS_MODULE` definition for built-in vs module code.  
Dependencies/integration: foundational for linker sections, boot ordering, modpost section mismatch checks, LTO handling, and early command-line parsing.  
Risks/study notes: this header encodes many build/link-time invariants; misuse of init/exit annotations can create section mismatch bugs or discarded-code references that only surface at build/runtime.

## `sources/bpf-next/include/linux/init_ohci1394_dma.h`
Purpose: optional early-init hook declarations for OHCI1394 DMA setup.  
Important symbols: `init_ohci1394_dma_early` and `init_ohci1394_dma_on_all_controllers()`, both only present under `CONFIG_PROVIDE_OHCI1394_DMA_INIT`.  
Dependencies/integration: niche boot-time FireWire/DMA initialization path.  
Risks/study notes: entirely config-gated; no stubs are provided, so includers must compile-condition their use.

## `sources/bpf-next/include/linux/init_syscalls.h`
Purpose: init-time filesystem/syscall-like helpers used before normal userspace/syscall context exists.  
Important symbols: `init_mount`, `init_umount`, `init_chdir`, `init_mkdir`, `init_pivot_root`, and similar wrappers, all annotated `__init`.  
Dependencies/integration: used by early boot/initramfs/rootfs setup code.  
Risks/study notes: these functions live in init memory and disappear later; callers must be boot-only.

## `sources/bpf-next/include/linux/init_task.h`
Purpose: declarations and small helpers for the statically initialized `init_task` context.  
Important symbols: externs for `init_files`, `init_fs`, `init_nsproxy`, `INIT_PREV_CPUTIME()` macro, `INIT_TASK_COMM`, and `__init_thread_info` section annotation.  
Dependencies/integration: supports early task/process bootstrap and scheduler/task-struct static initialization.  
Risks/study notes: much of the actual structure assembly is elsewhere; this header mainly exposes pieces needed to construct the initial task safely under varying accounting configs.

## `sources/bpf-next/include/linux/initrd.h`
Purpose: kernel initrd/initramfs state declarations and early-memory handling hooks.  
Important symbols: `rd_image_start`, `rd_size`, `initrd_start/end`, physical initrd location/size, `reserve_initrd_mem()`, `wait_for_initramfs()`, `free_initrd_mem()`, `console_on_rootfs()`.  
Dependencies/integration: ties bootloader-provided initrd, built-in initramfs, and early rootfs population together.  
Risks/study notes: some interfaces are only meaningful with `CONFIG_BLK_DEV_INITRD`; callers must distinguish built-in initramfs symbols from external initrd memory management.

## `sources/bpf-next/include/linux/inotify.h`
Purpose: small kernel-side augmentation over UAPI inotify definitions.  
Important symbols: `ALL_INOTIFY_BITS`, the aggregate of all supported inotify event/mask flags.  
Dependencies/integration: useful for mask validation or filtering in fs/notification code.  
Risks/study notes: this macro must stay synchronized with UAPI flag space; omission/addition bugs would affect event mask handling.

## `sources/bpf-next/include/linux/input.h`
Purpose: primary kernel input subsystem API and object model.  
Important symbols: `struct input_dev`, `input_handler`, `input_handle`, `ff_device`, capability bitmaps, registration/lifecycle APIs, event reporting helpers, polling support, keycode helpers, multitouch/FF integration points, and timestamp handling.  
Dependencies/integration: central header for all input device drivers and handlers; integrates device model, timers, IRQ-safe event delivery, keymaps, force feedback, and multitouch.  
Risks/study notes: locking/context rules are critical and documented inline: some callbacks run under `event_lock` with interrupts off and must not sleep, while open/close/flush use mutex context.

## `sources/bpf-next/include/linux/input/ad714x.h`
Purpose: platform-data schema for AD714x capacitive input devices configured as sliders, wheels, touchpads, and buttons.  
Important symbols: per-widget structs (`ad714x_slider_plat`, `wheel`, `touchpad`, `button`) and `struct ad714x_platform_data`, which also carries stage/system register presets and IRQ flags.  
Dependencies/integration: consumed by board/platform-data based AD714x drivers.  
Risks/study notes: configuration is highly board-specific and index-based; stage register arrays are raw hardware programming data with no local validation.

## `sources/bpf-next/include/linux/input/adxl34x.h`
Purpose: extensive platform-data contract for ADXL34x accelerometer input drivers.  
Important symbols: `struct adxl34x_platform_data` covers offsets, tap/activity/free-fall thresholds and timings, rate/range, power/FIFO/orientation options, IRQ pin selection, and event-code mapping; many bitfield macros encode register settings.  
Dependencies/integration: used by board code to tailor input-event reporting semantics and hardware behavior.  
Risks/study notes: very powerful but easy to misconfigure because it mixes electrical setup, motion-detection policy, and Linux input key/axis mapping in one struct.

## `sources/bpf-next/include/linux/input/as5011.h`
Purpose: minimal platform-data for AS5011 joystick/touch input hardware.  
Important symbols: `struct as5011_platform_data` with IRQ number/flags and X/Y threshold chars.  
Dependencies/integration: consumed by the AS5011 driver for board-specific interrupt and threshold setup.  
Risks/study notes: thresholds are plain `char`, so signedness/range assumptions matter.

## `sources/bpf-next/include/linux/input/cma3000.h`
Purpose: platform-data definitions for CMA3000 accelerometer driver configuration.  
Important symbols: mode/range constants and `struct cma3000_platform_data` with fuzz, g-range, operating mode, motion/free-fall thresholds/timers, and IRQ flags.  
Dependencies/integration: board-level setup for the CMA3000 driver.  
Risks/study notes: mode and threshold fields are raw register-style values; header comments explain units only partially, so driver code is needed for full interpretation.

## `sources/bpf-next/include/linux/input/elan-i2c-ids.h`
Purpose: ACPI device ID whitelist for Elan I2C/SMBus touchpads.  
Important symbols: static `elan_acpi_id[]` table listing supported ELAN ACPI HID strings, including a commented-out known-bad ID.  
Dependencies/integration: intended for `MODULE_DEVICE_TABLE(acpi, ...)` style matching in Elan drivers.  
Risks/study notes: this is compatibility-critical enumeration data; comments document model-specific exceptions, so updates require hardware validation.

## `sources/bpf-next/include/linux/input/kxtj9.h`
Purpose: platform-data for KXTJ9 accelerometer drivers.  
Important symbols: `struct kxtj9_platform_data` with polling intervals, axis remap/negation, resolution/g-range bits, and optional platform power/init callbacks.  
Dependencies/integration: bridges board orientation/power sequencing into the sensor driver.  
Risks/study notes: axis mapping and negation are easy sources of silent orientation bugs; callback presence implies legacy platform integration rather than pure firmware-described probing.

## `sources/bpf-next/include/linux/input/lm8333.h`
Purpose: public interface and platform data for the LM8333 keypad driver.  
Important symbols: opaque `struct lm8333`, `struct lm8333_platform_data` with matrix keymap and timing, plus exported 8-bit/block read/write helpers.  
Dependencies/integration: couples keypad matrix configuration with shared low-level chip accessors.  
Risks/study notes: helper exports imply multi-file driver architecture; timing values are in microseconds and directly hardware-facing.

## `sources/bpf-next/include/linux/input/matrix_keypad.h`
Purpose: common matrix-keypad keymap encoding and parsing helpers.  
Important symbols: `KEY()/KEY_ROW()/KEY_COL()/KEY_VAL()`, `MATRIX_SCAN_CODE()`, `struct matrix_keymap_data`, and helpers to build keymaps or parse DT properties.  
Dependencies/integration: used by many keypad drivers and board descriptions to convert row/column matrices into Linux keycodes.  
Risks/study notes: row/column packing uses fixed-width fields and max 32x32 assumptions; drivers must keep `row_shift` and matrix dimensions consistent.

## `sources/bpf-next/include/linux/input/mt.h`
Purpose: multitouch helper library interface for input drivers.  
Important symbols: MT flags, `struct input_mt_slot`, `struct input_mt`, slot value helpers, slot activity checks, slot initialization/destruction, reporting helpers, slot assignment/tracking, and pointer emulation helpers.  
Dependencies/integration: layered on top of the input core for touchscreen/touchpad drivers.  
Risks/study notes: tracking semantics depend on whether drivers opt into in-kernel tracking (`INPUT_MT_TRACK`) or manage IDs themselves; slot/frame usage is stateful and easy to misuse.

## `sources/bpf-next/include/linux/input/samsung-keypad.h`
Purpose: platform-data for Samsung keypad controllers.  
Important symbols: `struct samsung_keypad_platdata` with matrix keymap, row/col counts, autorepeat/wakeup flags, and GPIO configuration callback.  
Dependencies/integration: board-specific glue for Samsung keypad driver.  
Risks/study notes: hard limits are 8x8; GPIO setup is delegated to callback/platform code, so driver portability depends on correct external wiring support.

## `sources/bpf-next/include/linux/input/sh_keysc.h`
Purpose: platform-data for SuperH KEYSC keypad controller.  
Important symbols: `SH_KEYSC_MAXKEYS` and `struct sh_keysc_info` with mode enum, scan timing, delays, and fixed keycode array.  
Dependencies/integration: consumed by KEYSC driver for hardware mode and matrix key mapping.  
Risks/study notes: keycode table size is fixed at 64 and tied to KEYIN*KEYOUT layout; incorrect mode/timing values directly affect scan hardware behavior.

## `sources/bpf-next/include/linux/input/sparse-keymap.h`
Purpose: generic sparse keymap support for input devices where dense matrix tables are unsuitable.  
Important symbols: `struct key_entry`, entry-type constants (`KE_KEY`, `KE_SW`, etc.), lookup helpers, setup helper, and event reporting helpers.  
Dependencies/integration: used by input drivers that receive sparse scancodes and want common key/switch mapping logic.  
Risks/study notes: drivers may extend entry types privately, so consumers of tables must know the exact contract; `KE_VSW` requires runtime value supply.

## `sources/bpf-next/include/linux/input/touch-overlay.h`
Purpose: helper API for touch-overlay mapping/processing.  
Important symbols: map/setup, touchscreen abs extraction, mapping checks, per-contact processing, and frame sync functions operating on a `list_head`-managed overlay state.  
Dependencies/integration: integrates with `input_dev` and multitouch positions.  
Risks/study notes: API is opaque from this header alone; callers need implementation context to understand list ownership and mapping semantics.

## `sources/bpf-next/include/linux/input/touchscreen.h`
Purpose: generic touchscreen coordinate transformation helpers.  
Important symbols: `struct touchscreen_properties`, property parser, MT position setter, and direct reporting helper.  
Dependencies/integration: translates firmware/device properties like inversion and axis swap into normalized input reports.  
Risks/study notes: correctness depends on whether caller marks the device as multitouch and on proper max_x/max_y initialization before coordinate transformation.

## `sources/bpf-next/include/linux/input/tps6507x-ts.h`
Purpose: board-specific init data for TPS6507x touchscreen support.  
Important symbols: `struct touchscreen_init_data` with poll period, minimum pressure, and ID/version metadata.  
Dependencies/integration: likely used by touchscreen driver during platform-style probing.  
Risks/study notes: legacy naming/comments indicate old I2C/platform integration style; units are mixed (ms plus raw 16-bit IDs/pressure).

## `sources/bpf-next/include/linux/input/vivaldi-fmap.h`
Purpose: function-row physical mapping support for ChromeOS Vivaldi keyboards.  
Important symbols: `VIVALDI_MAX_FUNCTION_ROW_KEYS`, `struct vivaldi_data`, and `vivaldi_function_row_physmap_show()`.  
Dependencies/integration: used by keyboard drivers to expose top-row physical mapping consistently to userspace/firmware consumers.  
Risks/study notes: fixed maximum of 24 keys; mapping stores physical scan/usage identifiers, not Linux keycodes.

## `sources/bpf-next/include/linux/instruction_pointer.h`
Purpose: lightweight helpers for obtaining return/current instruction pointers.  
Important symbols: `_RET_IP_` via `__builtin_return_address(0)` and `_THIS_IP_` via local label address.  
Dependencies/integration: used in tracing, debugging, and lightweight call-site tagging.  
Risks/study notes: semantics depend on compiler/architecture support and can be fragile in heavily optimized or unusual control-flow contexts.

## `sources/bpf-next/include/linux/instrumentation.h`
Purpose: annotations for marking instrumentation-safe regions in `noinstr` code.  
Important symbols: `instrumentation_begin()` / `instrumentation_end()` emit objtool annotations when `CONFIG_NOINSTR_VALIDATION` is enabled, otherwise become no-ops.  
Dependencies/integration: tightly coupled to objtool validation and low-level entry/exit code requirements.  
Risks/study notes: comments explain a subtle nesting/control-flow pitfall that requires `_end()` to be a real NOP instruction; this is easy to misuse without reading the rationale.

## `sources/bpf-next/include/linux/instrumented.h`
Purpose: generic wrappers for manual memory-access instrumentation that compiler auto-instrumentation cannot cover.  
Important symbols: read/write/atomic access hooks for KASAN/KCSAN/KMSAN, usercopy hooks, memcpy hooks, and `instrument_get_user`/`instrument_put_user` helpers.  
Dependencies/integration: used in low-level copy/memory primitives and atomic access sites; depends on sanitizer-specific headers.  
Risks/study notes: these wrappers separate before/after phases for usercopy/memcpy, so callers must invoke both sides correctly to keep KMSAN state accurate.

## `sources/bpf-next/include/linux/int_log.h`
Purpose: fixed-point integer log helper declarations.  
Important symbols: `intlog2()` and `intlog10()`, both returning values scaled by `2^24`.  
Dependencies/integration: math utility interface for callers that want deterministic fixed-point logs without floating point.  
Risks/study notes: input must be nonzero; scaling convention is unusual and documented in comments, so misuse is likely if callers assume plain integer logs.

## `sources/bpf-next/include/linux/integrity.h`
Purpose: core integrity subsystem declarations for key loading and inode-change tracking.  
Important symbols: `enum integrity_status`, `integrity_load_keys()`, `struct integrity_inode_attributes`, and inline store/change-detection helpers.  
Dependencies/integration: tied to CONFIG_INTEGRITY and inode i_version semantics, including stacked-filesystem handling.  
Risks/study notes: change detection intentionally uses device, inode number, and i_version together because i_version alone is insufficient on stacked filesystems.

## `sources/bpf-next/include/linux/intel-ish-client-if.h`
Purpose: public client-driver interface for Intel ISH/ISHTP devices.  
Important symbols: client/driver state enum, `struct ishtp_cl_driver`, message/request-block structs, driver registration, event callback registration, client allocation/link/connect/send APIs, ring sizing, state accessors, and device-data helpers.  
Dependencies/integration: couples ISHTP bus-style client drivers to firmware clients and host transport; spans DMA, logging, reset, workqueues, and connection management.  
Risks/study notes: interface is broad and stateful; correct sequencing of allocate/link/connect/destroy/unlink/free is critical, and connection-state transitions are externally visible.

## `sources/bpf-next/include/linux/intel_dg_nvm_aux.h`
Purpose: auxbus-facing data structures for Intel DG NVM devices.  
Important symbols: `INTEL_DG_NVM_REGIONS`, `struct intel_dg_nvm_region`, `struct intel_dg_nvm_dev`, and `auxiliary_dev_to_intel_dg_nvm_dev()`.  
Dependencies/integration: integrates with the auxiliary bus and resource management for NVM-related subdevices.  
Risks/study notes: exposes writable/erase behavior flags that likely affect safety-sensitive flash operations, but the policy logic is elsewhere.

## `sources/bpf-next/include/linux/intel_pmt_features.h`
Purpose: capability and feature taxonomy for Intel Platform Monitoring Technology.  
Important symbols: many `PMT_CAP_*` bit definitions, `enum pmt_feature_id`, `enum feature_layout`, `struct pmt_cap`, arrays of exported capability descriptors, and `pmt_feature_id_is_valid()`.  
Dependencies/integration: shared by VSEC/PMT auxiliary drivers and telemetry/crashlog/tracing clients to interpret feature discovery data.  
Risks/study notes: some bit positions are reused across feature classes with different meanings, so interpretation is feature-ID-specific, not globally uniform.

## `sources/bpf-next/include/linux/intel_rapl.h`
Purpose: shared data model and helper declarations for Intel RAPL powercap support across MSR/MMIO/TPMI interfaces.  
Important symbols: enums for interface/domain/register/primitives, `struct rapl_domain`, `rapl_package`, `rapl_if_priv`, `rapl_defaults`, primitive metadata, power-limit tracking, package PMU data, and package/domain add/remove helpers.  
Dependencies/integration: bridges powercap, CPU hotplug, optional perf PMU exposure, and multiple hardware transport backends.  
Risks/study notes: this is a rich internal contract with many per-interface overrides; unit conversions and raw-register access are backend-specific, so primitive handling is easy to get wrong without following `rapl_if_priv` and `rapl_defaults`.

## `sources/bpf-next/include/linux/intel_tcc.h`
Purpose: public API for Intel TCC thermal-control helpers.  
Important symbols: getters/setters for TjMax, offset, current temperature, and offset mask.  
Dependencies/integration: small abstraction over CPU thermal control logic.  
Risks/study notes: API is CPU-index based and exposes mutable offset setting, so callers must understand privilege/policy constraints from implementation.

## `sources/bpf-next/include/linux/intel_th.h`
Purpose: buffer-sink registration API for Intel Trace Hub MSC/MSU.  
Important symbols: MSC mode enum, `struct msu_buffer` callback table, registration/unregistration, window unlock, and module helper macro.  
Dependencies/integration: sink drivers plug into Trace Hub buffer assignment/allocation/activation lifecycle using scatter-gather windows.  
Risks/study notes: callback contract is stateful and hardware-coupled; `ready()` must coordinate with `intel_th_msc_window_unlock()` to return locked windows to hardware.

## `sources/bpf-next/include/linux/intel_tpmi.h`
Purpose: external interface for Intel TPMI core discovery/control helpers.  
Important symbols: version parsing macros, supported TPMI IDs, and accessors for platform data, auxiliary resources, feature status, and debugfs directory.  
Dependencies/integration: auxbus clients use this to discover TPMI resources and access control/status metadata.  
Risks/study notes: feature status returns read/write blocking information, implying policy enforcement outside the client; IDs are sparse and some are special meta IDs.

## `sources/bpf-next/include/linux/intel_vsec.h`
Purpose: core shared definitions for Intel VSEC/DVSEC-based auxiliary device discovery, especially PMT-related features.  
Important symbols: VSEC capability bits and IDs, `struct intel_vsec_header`, quirk flags, PMT callback/dependency structures, `intel_vsec_platform_info`, `intel_vsec_device`, telemetry region/group structs, aux-device helpers, registration APIs, and optional PMT region lookup.  
Dependencies/integration: central glue between PCI/ACPI discovery tables, auxiliary bus devices, TPMI/PMT clients, and platform mapping data.  
Risks/study notes: the header encodes multiple discovery sources and quirk paths; feature dependencies and capability bits make probe ordering and supplier availability part of the contract.

## `sources/bpf-next/include/linux/interconnect-clk.h`
Purpose: helper API for exposing clocks as interconnect providers.  
Important symbols: `struct icc_clk_data`, `icc_clk_register()`, devm wrapper, and unregister.  
Dependencies/integration: bridges common clock framework objects into the interconnect bandwidth/QoS framework.  
Risks/study notes: each entry binds a clock to master/slave node IDs, so ID consistency with the interconnect topology is the key correctness requirement.

## `sources/bpf-next/include/linux/interconnect-provider.h`
Purpose: provider-side interconnect framework API and topology model.  
Important symbols: `icc_node_data`, `icc_onecell_data`, `struct icc_provider`, `struct icc_node`, graph/xlate helpers, standard aggregation, node/provider registration APIs, and CONFIG_INTERCONNECT stubs.  
Dependencies/integration: used by SoC interconnect controller drivers to register nodes, links, bandwidth aggregation, and DT translation.  
Risks/study notes: aggregation and `set()` semantics are provider-defined; inter-provider behavior depends on `inter_set`, and disabled-config stubs return various `-ENOTSUPP`/`ERR_PTR` values that callers must handle.

## `sources/bpf-next/include/linux/interconnect.h`
Purpose: consumer-side interconnect bandwidth API.  
Important symbols: bandwidth-unit conversion macros, `ICC_ALLOC_DYN_ID`, `struct icc_bulk_data`, path acquisition APIs, enable/disable, bandwidth/tag setters, name access, and bulk helpers with stubbed-out disabled-config behavior.  
Dependencies/integration: used by device drivers to request bus/interconnect performance constraints, usually from DT-described paths.  
Risks/study notes: unit macros are easy to misuse because some are bytes/sec and some bits/sec conversions; in no-INTERCONNECT builds most APIs silently no-op or return NULL, so consumers must degrade gracefully.
