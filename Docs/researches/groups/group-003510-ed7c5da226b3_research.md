## `sources/bpf-next/drivers/virtio/virtio_ring.c`
Purpose: core virtqueue/vring implementation shared by virtio transports. It owns queue allocation, DMA mapping, split vs packed ring operations, notification suppression, buffer add/get paths, resize/reset, interrupt dispatch, and exported helpers used by other drivers.

Important symbols/configuration: `struct vring_virtqueue` is the central runtime object; `enum vq_layout` selects split/packed and `IN_ORDER` variants; `struct virtqueue_ops` abstracts per-layout operations; `vring_use_map_api()` gates DMA API vs direct physical addressing; `CONFIG_VIRTIO_HARDEN_NOTIFICATION`, `DEBUG`, `VIRTIO_RING_F_INDIRECT_DESC`, `VIRTIO_RING_F_EVENT_IDX`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_IN_ORDER`, and `VIRTIO_F_ORDER_PLATFORM` materially change behavior.

Dependencies: Linux virtio core APIs, DMA mapping APIs, scatterlists, memory barriers (`virtio_mb/wmb/rmb`), Xen quirk detection, KMSAN hooks, and device-specific `virtio_config_ops` callbacks such as queue reset/enable. Exported APIs include `virtqueue_add_*`, `virtqueue_kick*`, `virtqueue_get_buf*`, `virtqueue_resize/reset`, DMA map helpers, and address queries.

Integration role: this file is the transport-neutral engine behind most virtio drivers. Higher-level drivers create queues via `vring_create_virtqueue[_map]`, feed SGs through `virtqueue_add_*`, consume completions via `virtqueue_get_buf*`, and receive callbacks through `vring_interrupt()`.

Risks: correctness depends on subtle descriptor bookkeeping and barrier placement; packed-ring wrap-counter logic is easy to regress; resize/reset paths rely on device support hooks and can leave queues degraded on partial failure; mixed DMA/no-DMA mode and indirect descriptors create multiple cleanup paths; bad peer behavior marks queues `broken` and can permanently stop progress.

Study notes: trace one lifecycle per layout: create -> `virtqueue_add_*` -> `virtqueue_kick_prepare/notify` -> interrupt -> `virtqueue_get_buf_ctx`; compare split free-list management (`free_head`, `desc_extra.next`) against packed descriptor-state tracking (`last`, `num`, wrap counters); exported DMA helpers are also part of the ABI surface for transports/drivers that pre-map buffers.

## `sources/bpf-next/drivers/virtio/virtio_rtc_arm.c`
Purpose: provides Arm-specific cross-timestamp parameters for virtio RTC PTP support.

Important symbols/configuration: `viortc_hw_xtstamp_params()` hardcodes `VIRTIO_RTC_COUNTER_ARM_VCT` and `CSID_ARM_ARCH_COUNTER`. No runtime feature probing here.

Dependencies: `<linux/clocksource_ids.h>`, UAPI `virtio_rtc.h`, and internal RTC driver header.

Integration role: consumed by `virtio_rtc_ptp.c` to match device-provided cross timestamps with the kernel’s system counter source.

Risks: architecture-specific hardcoding means incorrect pairing would break crosststamp support; there is no fallback logic in this file.

Study notes: this is the strong Arm implementation paired with the weak default stub in `virtio_rtc_ptp.c`.

## `sources/bpf-next/drivers/virtio/virtio_rtc_class.c`
Purpose: wraps one virtio RTC clock as a Linux RTC class device, exposing time/alarm operations to userspace.

Important symbols/configuration: `struct viortc_class` binds `viortc_dev`, `rtc_device`, `vio_clk_id`, and a `stopped` flag protected by `rtc_lock()`. `viortc_class_ops` wires `.read_time`, `.read_alarm`, `.set_alarm`, `.alarm_irq_enable`. `viortc_class_init()` disables unsupported RTC features and sets `rtc->range_max`.

Dependencies: RTC core, time conversion helpers, overflow checks, internal messaging helpers like `viortc_read()`, `viortc_set_alarm()`, and `viortc_set_alarm_enabled()`.

Integration role: created by the core driver only for suitable UTC-like clocks. `viortc_class_alarm()` converts virtio alarm notifications into `rtc_update_irq()` events.

Risks: only one RTC-class clock is supported by the core; `stopped` must be respected during teardown to avoid accessing dead queues; nanosecond-to-seconds conversion drops subsecond precision by design; alarm time overflow is explicitly rejected.

Study notes: `viortc_class_get_locked()` is the gatekeeper for all RTC ops; removal path uses `viortc_class_stop()` rather than unregister-time synchronization in this file.

## `sources/bpf-next/drivers/virtio/virtio_rtc_driver.c`
Purpose: main virtio RTC driver. It discovers queues, builds request/response messages, exposes clocks as RTC/PTP devices, handles alarm notifications, and manages probe/remove/freeze/restore.

Important symbols/configuration: `struct viortc_dev` holds virtqueues, RTC/PTP registrations, and alarm buffers; `struct viortc_msg` models an async requestq transaction with completion and refcount; message helper macros (`VIORTC_DECLARE_MSG_HDL_ONSTACK`, `VIORTC_MSG_WRITE`, `VIORTC_MSG_READ`) encode/decode little-endian virtio RTC messages. `VIORTC_REQUESTQ` and `VIORTC_ALARMQ` define queue order.

Dependencies: virtio queue APIs, UAPI `virtio_rtc.h`, RTC/PTP helper modules via `virtio_rtc_internal.h`, PM sleep hooks, and device feature bits like `VIRTIO_RTC_F_ALARM`.

Integration role: owns virtio transport interaction for this subsystem. Higher-level class/PTP code calls `viortc_read*`, `viortc_set_alarm*`, etc., which all funnel through `viortc_msg_xfer()` over the request queue.

Risks: message lifetime is subtle because timeouts intentionally leave completion ownership to the callback/device removal path; queue callbacks disable/re-enable interrupts in a loop and depend on correct locking; restore path unconditionally indexes `VIORTC_ALARMQ` before the `have_alarms` check, so its safety depends on the feature layout established earlier; short or malformed responses are treated as hard protocol errors.

Study notes: follow the probe sequence: allocate `viortc_dev` -> init queues -> `virtio_device_ready()` -> fetch clock inventory -> register RTC/PTP -> pre-populate alarmq. The callback path is reusable: `viortc_do_cb()` drains used buffers and delegates queue-specific handling.

## `sources/bpf-next/drivers/virtio/virtio_rtc_internal.h`
Purpose: internal interface contract for the virtio RTC subsystem.

Important symbols/configuration: forward declarations for `viortc_dev`, `viortc_class`, and `viortc_ptp_clock`; prototypes for request helpers, RTC/PTP hooks, and `viortc_hw_xtstamp_params()`. `IS_ENABLED(CONFIG_VIRTIO_RTC_PTP)` and `IS_ENABLED(CONFIG_VIRTIO_RTC_CLASS)` decide whether real implementations or inline stubs are exposed.

Dependencies: device model, PTP kernel headers, standard kernel types/errors.

Integration role: shared header tying together driver core, RTC class bridge, platform-specific crosststamp provider, and PTP support without exposing those internals outside the subsystem.

Risks: stub behavior matters: PTP register returns `NULL`, PTP unregister returns `-ENODEV`, RTC class init/register return `ERR_PTR(-ENODEV)`/`-ENODEV`; callers must distinguish “feature compiled out” from runtime device errors.

Study notes: compile-time feature gating is centralized here, so most callers can write straight-line code with normal error checks.

## `sources/bpf-next/drivers/virtio/virtio_rtc_ptp.c`
Purpose: exposes virtio RTC clocks as PTP clocks, including optional device/system cross-timestamp support.

Important symbols/configuration: `struct viortc_ptp_clock` carries `ptp_clock`, `ptp_clock_info`, `vio_clk_id`, and `have_cross`; weak `viortc_hw_xtstamp_params()` defaults to `-EOPNOTSUPP`; `viortc_ptp_info_template` defines unsupported adjust/set ops and supported read ops; `viortc_ptp_getcrosststamp()` bridges device-provided crosstamps into `get_device_system_crosststamp()`.

Dependencies: PTP kernel API, internal request helpers `viortc_read()`, `viortc_read_cross()`, `viortc_cross_cap()`, and platform-specific hw-counter mapping.

Integration role: registered by the core driver per exposed virtio RTC clock. Supplies read-only PHC semantics, plus crosststamp when both the kernel platform and device support the same counter source.

Risks: crosststamp depends on a strict match between current kernel clocksource snapshot and `viortc_hw_xtstamp_params()` output; unsupported or mismatched clocksource IDs return `-EOPNOTSUPP`; oversized nanosecond values are rejected before converting to `ktime_t`/`timespec64`.

Study notes: there are two capability gates for crosststamp: platform support (`viortc_hw_xtstamp_params`) and device support (`viortc_cross_cap`). If `have_cross` is false, `.getcrosststamp` is nulled before registration.

## `sources/bpf-next/drivers/virtio/virtio_vdpa.c`
Purpose: adapts a `vdpa_device` into a Linux `virtio_device`, using vrings created by `virtio_ring.c` and vDPA config ops for queue/config control.

Important symbols/configuration: `struct virtio_vdpa_device` embeds `struct virtio_device`; `virtio_vdpa_setup_vq()` allocates/configures one queue, selects notification method (`kick_vq` vs `kick_vq_with_data`), maps ring memory, sets queue addresses/state, and marks readiness; `virtio_vdpa_config_ops` implements the virtio transport hooks for the synthetic device.

Dependencies: vDPA core APIs, virtio core, vring helpers, IRQ affinity helpers (`group_cpus_evenly`), and transport feature filtering via `vring_transport_features()`.

Integration role: this is the bridge layer allowing ordinary virtio drivers to bind atop vDPA-backed devices. Probe registers a synthetic virtio device with the vDPA bus as backend.

Risks: queue setup is feature-sensitive and partially stateful; `VIRTIO_F_NOTIFICATION_DATA` is cleared if backend lacks `kick_vq_with_data`; queue size/min/max handling depends on optional backend ops; error unwinding must deactivate queues and delete vrings in the correct order; affinity mask creation can fail separately from queue creation.

Study notes: follow the transport boundary carefully: virtio drivers see a normal `virtio_device`, while all hardware actions translate to `vdpa_config_ops`. `vdev->vmap` is populated from queue 0’s map for later DMA helper use.

## `sources/bpf-next/drivers/w1/Kconfig`
Purpose: top-level Kconfig entry for Dallas 1-wire support.

Important symbols/configuration: `menuconfig W1` controls the subsystem and builds module `wire`; `W1_CON` optionally enables connector-based userspace communication and defaults to `y` when `CONNECTOR` is available; it includes `masters/Kconfig` and `slaves/Kconfig`.

Dependencies: `HAS_IOMEM` for the subsystem, `CONNECTOR` for netlink/connector-style userspace messaging.

Integration role: build-time entry point for the whole W1 stack and its master/slave drivers.

Risks: enabling `W1_CON` exposes command/event plumbing to userspace; the help text documents three message classes, which implies kernel/userspace API expectations outside this snippet.

Study notes: this file is configuration glue, not runtime logic; useful for understanding which master drivers below are selectable.

## `sources/bpf-next/drivers/w1/Makefile`
Purpose: build rules for the W1 core and its subdirectories.

Important symbols/configuration: `obj-$(CONFIG_W1) += wire.o`; `wire-objs := w1.o w1_int.o w1_family.o w1_netlink.o w1_io.o`; always descends into `masters/` and `slaves/`.

Dependencies: `CONFIG_W1`.

Integration role: defines the composition of the core W1 module and ensures master/slave subtrees are considered during build.

Risks: none at runtime; build composition shows that `w1_netlink.o` is linked into the core whenever `CONFIG_W1` is enabled, with finer behavior likely gated in source.

Study notes: useful for mapping where bus framework logic lives versus per-master transport drivers.

## `sources/bpf-next/drivers/w1/masters/Kconfig`
Purpose: Kconfig menu for available 1-wire bus master drivers.

Important symbols/configuration: separate tristate options for AMD AXI, Matrox, DS2490 USB, DS2482 I2C, MXC, GPIO, OMAP HDQ, SGI, and UART masters; several entries use architecture or bus dependencies (`PCI`, `USB`, `I2C`, `ARCH_MXC`, `SERIAL_DEV_BUS`, etc.).

Dependencies: platform-specific buses/subsystems per driver.

Integration role: build-time selector for the concrete transport drivers that register `w1_bus_master` instances.

Risks: some help text notes hardware-specific timing behavior; `COMPILE_TEST` on some entries encourages broader build coverage without guaranteeing runtime support.

Study notes: this menu explains why the following C files are mutually independent implementations of the same W1 master interface.

## `sources/bpf-next/drivers/w1/masters/Makefile`
Purpose: build rules for W1 master drivers.

Important symbols/configuration: each `CONFIG_*` maps to one object, including `amd_axi_w1.o`, `ds2482.o`, `ds2490.o`, `matrox_w1.o`, `mxc_w1.o`, `omap_hdq.o`, `sgi_w1.o`, `w1-gpio.o`, `w1-uart.o`.

Dependencies: per-driver Kconfig symbols.

Integration role: straightforward mapping from configuration to compiled transport backends.

Risks: none beyond build composition.

Study notes: confirms module/object naming used by Kconfig help text.

## `sources/bpf-next/drivers/w1/masters/amd_axi_w1.c`
Purpose: platform driver for AMD AXI 1-wire programmable-logic host IP.

Important symbols/configuration: register map and opcodes (`AXIW1_*`), `struct amd_axi_w1_local`, IRQ-driven wait helper `amd_axi_w1_wait_irq_interruptible_timeout()`, and W1 callbacks `amd_axi_w1_touch_bit`, `amd_axi_w1_read_byte`, `amd_axi_w1_write_byte`, `amd_axi_w1_reset_bus`. Probe validates `AXIW1_IPID` and only accepts major version `1`.

Dependencies: MMIO, IRQs, platform resources, enabled clock, and W1 core registration via `w1_add_master_device()`.

Integration role: wraps this IP as a `w1_bus_master` with byte/bit/reset primitives, relying on hardware timing rather than GPIO bit-banging.

Risks: error paths in low-level ops return “inactive bus” values because W1 callbacks lack rich error channels; busy-wait loops mixed with interrupt waits can hang functionality if status bits/IRQs misbehave; version check is conservative and rejects future incompatible IPs.

Study notes: READY and DONE interrupts gate every command; software reset plus register clearing happens before registration.

## `sources/bpf-next/drivers/w1/masters/ds2482.c`
Purpose: I2C driver for Maxim DS2482/DS2484 1-wire bridge chips, supporting 1 or 8 channels.

Important symbols/configuration: module params `active_pullup` and `extra_config`; command/register constants for DS2482; `struct ds2482_data` caches current channel/read pointer/config; `struct ds2482_w1_chan` exposes each channel as a separate `w1_bus_master`. Core helpers include `ds2482_wait_1wire_idle()`, `ds2482_set_channel()`, and per-operation W1 callbacks.

Dependencies: SMBus byte/byte-data transactions, optional regulator `vcc`, mutex serialization, and W1 core.

Integration role: translates W1 bit/byte/reset/triplet/pullup operations into DS2482 commands, multiplexing up to 8 independent 1-wire masters over one I2C device.

Risks: helper functions often return `-1` rather than standard errno values; channel selection and read-pointer caching must stay coherent under lock; device reset status is used as identity probing, so unusual silicon behavior could fail detection; global module params affect all buses.

Study notes: `ds2482_calculate_config()` builds the complement-encoded config byte required by hardware; multi-channel support is implemented as multiple registered masters sharing one `ds2482_data` mutex.

## `sources/bpf-next/drivers/w1/masters/ds2490.c`
Purpose: USB driver for DS2490/DS9490R USB-to-1-wire bridge.

Important symbols/configuration: extensive USB vendor command constants, `struct ds_device`, `struct ds_status`, and a large set of helpers for control/status/data endpoints. W1 integration includes custom search (`ds9490r_search`), strong-pullup management, block I/O, and standard reset/read/write callbacks.

Dependencies: USB control, interrupt, and bulk transfers; W1 core; dynamic allocations for block/search buffers; endpoint altsetting selection.

Integration role: presents the USB bridge as a capable `w1_bus_master`, including efficient hardware-assisted ROM search and optional strong pull-up timing.

Risks: device state can wedge if command/data FIFOs are not drained correctly; comments document endpoint halt/input-buffer edge cases; some disabled code notes DMAability requirements; search queues found IDs outside the bus mutex to avoid locking issues, which is correct but subtle.

Study notes: `ds_reset_device()` is important defensive reinitialization before registering the bus; `ds9490r_search()` is hardware-specific and differs substantially from generic bit-level search logic.

## `sources/bpf-next/drivers/w1/masters/matrox_w1.c`
Purpose: PCI driver using Matrox G400 VGA DDC GPIO-like registers as a 1-wire transport.

Important symbols/configuration: `struct matrox_device`, DDC register offsets/masks, MMIO register access helpers, and W1 callbacks limited to `read_bit`/`write_bit`.

Dependencies: PCI resource 1, manual `ioremap`, Matrox-specific register protocol, W1 core.

Integration role: very thin transport layer exposing only line-level bit operations, leaving higher W1 protocol logic to the core.

Risks: hardware support is narrowly scoped to G400; uses tristate-style pins rather than true open-drain; manual resource mapping lacks devm cleanup and depends on precise BAR expectations.

Study notes: this is one of the simplest masters here: no byte/reset hardware acceleration, just GPIO-like line access.

## `sources/bpf-next/drivers/w1/masters/mxc_w1.c`
Purpose: platform driver for Freescale/NXP MXC 1-wire controller.

Important symbols/configuration: MXC register definitions, `struct mxc_w1_device`, low-level `mxc_w1_ds2_reset_bus()` and `mxc_w1_ds2_touch_bit()` using time-based polling, and probe-time clock divider setup to target a 1 MHz time base.

Dependencies: platform MMIO, functional clock, W1 core.

Integration role: registers a hardware-timed W1 master with reset and touch-bit primitives.

Risks: timing assumes the derived clock stays near 1 MHz; warnings indicate degraded behavior with low or imprecise clock rates; ops return fallback values on timeout with no richer propagation.

Study notes: controller only exposes reset/touch-bit here, enough for the W1 core to synthesize higher operations.

## `sources/bpf-next/drivers/w1/masters/omap_hdq.c`
Purpose: OMAP HDQ/1-Wire controller driver supporting HDQ mode and 1-wire mode.

Important symbols/configuration: HDQ register/bit definitions, `struct hdq_data`, interrupt-driven transfer completion, runtime PM hooks, module param `w1_id` for HDQ-mode slave discovery, and mode selection via DT property `ti,mode`. W1 mode adds `triplet`; HDQ mode installs a custom single-slave search.

Dependencies: platform MMIO, IRQs, runtime PM, OF matching, wait queues, mutex/spinlock coordination, W1 core.

Integration role: adapts a controller that can operate either as HDQ or W1, exposing appropriate W1 master callbacks based on DT configuration.

Risks: `omap_w1_master` is a file-scope static object mutated at probe time, which is fragile if multiple devices with different modes coexist; IRQ-status handling is shared-state and timing-sensitive; runtime PM failures short-circuit reads/writes/reset.

Study notes: HDQ mode is not a full normal W1 bus search; it fabricates one ROM ID using `w1_id` and CRC, reflecting protocol limitations documented in comments.

## `sources/bpf-next/drivers/w1/masters/sgi_w1.c`
Purpose: platform driver for SGI ASIC one-wire support.

Important symbols/configuration: `MCR_PACK()` encodes pulse/sample timings into the controller register; `sgi_w1_wait()`, `sgi_w1_reset_bus()`, and `sgi_w1_touch_bit()` implement the two required primitives; optional platform data `dev_id` is copied into `w1_bus_master.dev_id`.

Dependencies: platform MMIO, optional platform data header `sgi-w1.h`, W1 core.

Integration role: minimal hardware-backed W1 master implementation for SGI systems.

Risks: polling loop waits indefinitely for `MCR_DONE`; no timeout/error path exists in `sgi_w1_wait()`; timing constants are hardcoded in register writes.

Study notes: like `mxc_w1.c`, this driver relies on the W1 core for higher-level protocol assembly and only provides reset/touch-bit building blocks.
