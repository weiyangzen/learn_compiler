## `sources/bpf-next/drivers/hid/wacom_wac.c`
Purpose: core Wacom HID/input translation layer. This file decodes raw report formats for many device families, maps HID usages into Linux input capabilities/events, manages pad/pen/touch/battery state, and publishes the device ID table used for driver binding.

Important symbols/configuration: `touch_arbitration` module param gates pen-vs-touch suppression; per-family IRQ parsers like `wacom_graphire_irq`, `wacom_intuos_irq`, `wacom_tpc_irq`, `wacom_bpt_irq`, `wacom_wireless_irq`, `wacom_remote_irq`; HID-generic path is split into `wacom_wac_usage_mapping`, `wacom_wac_event`, `wacom_wac_report`; setup helpers `wacom_setup_*_input_capabilities`, `wacom_setup_device_quirks`; feature tables `wacom_features_*` encode model geometry, pressure limits, packet lengths, button counts, partner device IDs, and quirks; `wacom_ids[]` binds USB/BT/I2C/PCI Wacom products to those feature records.

Dependencies: internal headers `wacom_wac.h` and `wacom.h`; Linux input/HID/power-supply/timer infrastructure; extensive reliance on `struct wacom_wac`, `struct wacom`, `struct input_dev`, HID report metadata, multitouch helpers, and LED helpers declared elsewhere.

Integration role: this is the behavioral center of the Wacom driver stack. Probe-time code elsewhere selects a `wacom_features_*` entry, then this file configures input devices and later consumes incoming reports to emit Linux input events. The HID-generic path also normalizes vendor-specific usages so newer descriptor-driven devices can share one reporting pipeline.

Risks: state handling is highly temporal and shared across pen/touch/pad paths (`shared->stylus_in_proximity`, `shared->touch_down`, `reporting_data`, `num_contacts_left`), so missed resets can cause stuck prox/buttons; many parsers trust exact packet layouts and lengths, making off-by-one or wrong-device routing dangerous; Bluetooth/frame-unpacking paths maintain derived timestamps and sequence tracking that are easy to regress; legacy compatibility behaviors (`ABS_MISC`, mangled tool IDs, ordered `BTN_TOOL_*` before `MSC_SERIAL`) are subtle but important to userspace.

Study notes: read this in layers: 1. feature tables and `wacom_wac_irq` dispatch, 2. one legacy parser family, 3. HID-generic mapping/event/report flow, 4. capability setup/quirk mutation. The code is mostly a report-decoder/state-machine collection rather than algorithmic logic.

## `sources/bpf-next/drivers/hid/wacom_wac.h`
Purpose: shared ABI/config header for the Wacom driver implementation. It defines report IDs, packet sizes, device/quirk enums, HID usage constants, classification macros, and the state structs consumed by `wacom_wac.c`.

Important symbols/configuration: packet/report constants like `WACOM_PKGLEN_*` and `WACOM_REPORT_*`; device IDs such as `STYLUS_DEVICE_ID` and `PAD_DEVICE_ID`; quirk bits `WACOM_QUIRK_*`; device type bits `WACOM_DEVICETYPE_*`; field classifiers `WACOM_BATTERY_USAGE`, `WACOM_PAD_FIELD`, `WACOM_PEN_FIELD`, `WACOM_FINGER_FIELD`, `WACOM_DIRECT_DEVICE`; enums for model families; main structs `wacom_features`, `wacom_shared`, `hid_data`, `wacom_remote_work_data`, `wacom_wac`.

Dependencies: Linux HID/types/kfifo headers and many kernel input/HID constants used in macros. Several fields imply contracts with other source files, especially `wacom.h` and worker/LED code not shown here.

Integration role: this header is the schema tying together probe-time feature selection, runtime report parsing, and cross-interface shared state. `wacom_features` entries in `wacom_wac.c` are instances of the layout defined here, and HID-generic classification depends on the usage macros here.

Risks: many flags and usage constants are overloaded into behavior branches; changing a macro or struct field meaning can silently break multiple report paths. `hid_data` is especially delicate because it accumulates per-report transient state across pen/pad/touch handlers.

Study notes: treat this as the decoder contract. Understanding `wacom_features` fields and the field-classifier macros makes the much larger `.c` file easier to follow.

## `sources/bpf-next/drivers/hsi/Kconfig`
Purpose: top-level Kconfig entry for HSI support.

Important symbols/configuration: `menuconfig HSI` creates the subsystem gate; `HSI_BOARDINFO` is an internal bool defaulting to `y`; subordinate menus are pulled in from `drivers/hsi/controllers/Kconfig` and `drivers/hsi/clients/Kconfig`.

Dependencies: Kconfig language only; no code symbols here.

Integration role: this file controls whether the HSI core and its client/controller trees are buildable. `HSI_BOARDINFO` is selected implicitly once `HSI` is enabled and feeds the Makefile composition.

Risks: minimal; the main thing to note is that everything under `drivers/hsi` is gated by `CONFIG_HSI`.

Study notes: useful as the entry point for tracing which HSI pieces can be built, but behavior is deferred to the subordinate Kconfig files and Makefiles.

## `sources/bpf-next/drivers/hsi/Makefile`
Purpose: build wiring for the HSI subsystem.

Important symbols/configuration: `obj-$(CONFIG_HSI) += hsi.o`; `hsi-objs := hsi_core.o`; `hsi-$(CONFIG_HSI_BOARDINFO) += hsi_boardinfo.o`; `obj-y += controllers/` and `obj-y += clients/` always descend into subdirs, with their contents still gated by their own configs.

Dependencies: `CONFIG_HSI` and `CONFIG_HSI_BOARDINFO` from Kconfig.

Integration role: defines the core composite object and ensures controller/client subdirectories are included in the build tree.

Risks: the unconditional `obj-y` subdir inclusion means per-file config guards in child Makefiles must be correct; otherwise dead or unwanted objects could creep in.

Study notes: short but important for understanding how `hsi_core.o` and optional `hsi_boardinfo.o` become `hsi.o`.

## `sources/bpf-next/drivers/hsi/clients/Kconfig`
Purpose: Kconfig for HSI client drivers.

Important symbols/configuration: `NOKIA_MODEM`, `CMT_SPEECH`, `SSI_PROTOCOL`, `HSI_CHAR`; dependency chains are explicit, especially `NOKIA_MODEM` requiring both `SSI_PROTOCOL` and `CMT_SPEECH`, and `SSI_PROTOCOL` depending on `PHONET` and `OMAP_SSI`.

Dependencies: `CONFIG_HSI` plus protocol/platform symbols.

Integration role: exposes the client drivers implemented under `drivers/hsi/clients/`, and encodes that the Nokia modem “meta-client” depends on the lower-level speech and SSI protocol pieces.

Risks: configuration coupling is significant. `NOKIA_MODEM` cannot stand alone, and `SSI_PROTOCOL` is platform-specific, so build availability is narrow by design.

Study notes: this is the quickest way to see the intended stack layering: modem wrapper on top of SSI protocol and CMT speech, plus an independent generic char device.

## `sources/bpf-next/drivers/hsi/clients/Makefile`
Purpose: build rules for HSI client drivers.

Important symbols/configuration: maps `CONFIG_NOKIA_MODEM`, `CONFIG_SSI_PROTOCOL`, `CONFIG_CMT_SPEECH`, and `CONFIG_HSI_CHAR` to `nokia-modem.o`, `ssi_protocol.o`, `cmt_speech.o`, and `hsi_char.o`.

Dependencies: corresponding Kconfig symbols.

Integration role: straightforward object selection layer connecting client Kconfig entries to compilation.

Risks: none beyond keeping symbol/object names aligned.

Study notes: confirms which source files correspond to each user-visible HSI client option.

## `sources/bpf-next/drivers/hsi/clients/cmt_speech.c`
Purpose: userspace-facing HSI speech transport driver for Nokia modem speech channels. It exposes a misc char device `cmt_speech`, allocates an mmap control/data page, queues control/data notifications, and drives asynchronous HSI transfers over named channels `"speech-control"` and `"speech-data"`.

Important symbols/configuration: global singleton `cs_char_data`; runtime objects `struct cs_char` and `struct cs_hsi_iface`; command/data state bits `SSI_CHANNEL_STATE_*`; queue helpers `cs_notify*`, `cs_pop_entry`; HSI lifecycle `cs_hsi_start`, `cs_hsi_stop`, `cs_hsi_buf_config`; async completion/error handlers for control/data reads and writes; userspace file ops `cs_char_read`, `cs_char_write`, `cs_char_ioctl`, `cs_char_mmap`; PM QoS use during configured data transfers via `cpu_latency_qos_*`.

Dependencies: HSI core APIs (`hsi_alloc_msg`, `hsi_async_read/write`, `hsi_claim_port`, `hsi_release_port`), SSI protocol helper hooks (`ssip_slave_*`), userspace ABI headers `linux/hsi/ssi_protocol.h` and `linux/hsi/cs-protocol.h`, miscdevice/file/mmap/waitqueue infrastructure.

Integration role: acts as a protocol-specific bridge between userspace and the HSI speech transport. It is not a tty-like stream; userspace exchanges 32-bit commands/events and shared-memory buffer configuration, while the driver performs asynchronous DMA-like transfers into the mapped page and notifies readiness via poll/read/fasync.

Risks: the design is singleton/global rather than per-device, so multi-instance support is effectively absent; many operations depend on precise state transitions (`iface_state`, `control_state`, `data_state`) under spinlocks and bottom-half disabling; `mmap` exposes one kernel page directly via `virt_to_page`, so buffer layout validation in `check_buf_params` is security-critical; queue overruns are intentionally lossy for data indications; teardown depends on `hsi_release_port()` flushing outstanding messages.

Study notes: read around the three planes separately: 1. char-device ABI, 2. control-channel command flow, 3. data-channel shared-memory flow. The real protocol ABI is in the external `cs-protocol.h`, but this file shows how the kernel side schedules and signals it.

## `sources/bpf-next/drivers/hsi/clients/hsi_char.c`
Purpose: generic HSI/SSI character driver exposing up to 16 channel device minors per HSI client. It gives userspace direct framed/stream read/write access plus ioctls for RX/TX config, break send/receive, reset, and wake-line PM control.

Important symbols/configuration: `HSC_DEVS`, `HSC_MSGS`, major/minor encoding macros, `max_data_size` module param; structs `hsc_channel` and `hsc_client_data`; message pool/list helpers; completion/destructor callbacks for RX/TX and break handling; config ioctls `HSC_SET_RX`, `HSC_SET_TX`, etc.; open/release reference counting with `hsi_claim_port`/`hsi_release_port`.

Dependencies: HSI core API, userspace ABI header `linux/hsi/hsi_char.h`, standard char-device/cdev infrastructure, scatterlist-backed `hsi_msg` buffers.

Integration role: this is the generic low-level client path, unlike `cmt_speech`’s protocol-specific shared-memory interface. Each HSI client gets a cdev spanning 16 minors, one per logical channel, and open file descriptors issue one outstanding read and one outstanding write at a time using preallocated `hsi_msg` buffers.

Risks: per-channel concurrency is intentionally strict (`HSC_CH_READ`, `HSC_CH_WRITE`, `HSC_CH_OPEN`, `HSC_CH_WLINE`), so userspace must tolerate `-EBUSY`; interruption paths flush the whole HSI client, affecting other channels on the same port; break reception broadcasts a zero-length completion to all reading channels; device numbering only reserves 2 bits each for controller and port IDs in the base-minor calculation, so scaling assumptions are hard-coded.

Study notes: the core pattern is “one channel, small fixed message pool, blocking async completion.” The break-handling path is worth attention because it mixes control signaling with queued read semantics.

## `sources/bpf-next/drivers/hsi/clients/nokia-modem.c`
Purpose: Nokia modem integration driver that sits on an HSI client device, manages modem reset IRQ/GPIO exposure, and dynamically instantiates the `ssi-protocol` and `cmt-speech` child HSI clients.

Important symbols/configuration: module param `pm`; `struct nokia_modem_device` holds IRQ/tasklet/GPIOs and child client pointers; `nokia_modem_gpio_probe` exports named GPIOs from DT; `do_nokia_modem_rst_ind_tasklet` forwards reset indication to `ssip_reset_event`; `nokia_modem_probe` creates and attaches two child clients using `hsi_new_client`; OF match table covers N900/N950/N9 compatibles.

Dependencies: device tree, GPIO consumer/export APIs, IRQ/tasklets, HSI core, and SSI protocol API. It assumes the presence of client drivers named `"ssi-protocol"` and `"cmt-speech"`.

Integration role: this is a board-level composition driver, not a transport implementation. It turns one modem-facing HSI endpoint plus DT-described GPIO/IRQ resources into a working modem stack by spawning the lower-level protocol clients and bridging reset events to SSI protocol state.

Risks: probe ordering matters because `device_attach` may return 0 and force `-EPROBE_DEFER`; GPIO export creates userspace-visible sysfs links, so cleanup must stay symmetric; reset handling uses a tasklet rather than threaded IRQ, which keeps logic small but constrains future work; `enable_irq_wake()` is not checked for failure here.

Study notes: read this as orchestration glue. Most substantive protocol behavior lives in the spawned `ssi_protocol` and `cmt_speech` drivers; this file mainly wires platform resources and lifecycle together.
