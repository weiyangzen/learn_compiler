## `sources/bpf-next/drivers/md/raid5.h`
- Purpose: primary internal header for MD RAID5/6 stripe-cache logic; documents stripe/buffer state machines, async parity/check/reconstruct flows, cache geometry, reshape handling, journaling/cache hooks, and worker-group layout.
- Important symbols: `struct stripe_head`, `struct r5dev`, `struct stripe_head_state`, `struct r5conf`, `enum check_states`, `enum reconstruct_states`, `enum r5dev_flags`, stripe state bits like `STRIPE_HANDLE`/`STRIPE_LOG_TRAPPED`, op bits like `STRIPE_OP_RECONSTRUCT`, algorithm constants and validators, plus helpers such as `r5_next_bio()` and `RAID5_STRIPE_*`.
- Dependencies/integration: pulls in XOR, DMA engine, local locks, MD types, async-tx-oriented op scheduling, page-size-dependent stripe layouts, journal types (`r5l_io_unit`, `ppl_io_unit`), and worker pools used by raid5 core implementation files.
- Risks/study notes: correctness depends on tightly specified flag/refcount transitions, partial lockless visibility outside `STRIPE_ACTIVE`, page-size conditional layout branches, and many concurrent subsystems (reshape, preread plugging, journal/cache, replacement disks, batching). This file is the map for understanding later `.c` files.

## `sources/bpf-next/drivers/media/Kconfig`
- Purpose: top-level media subsystem configuration menu; gates media core APIs, driver classes, ancillary subdrivers, and subtrees.
- Important symbols/config: `MEDIA_SUPPORT`, `MEDIA_SUPPORT_FILTER`, `MEDIA_SUBDRV_AUTOSELECT`, device-type booleans like `MEDIA_CAMERA_SUPPORT`, core toggles `VIDEO_DEV`, `MEDIA_CONTROLLER`, `DVB_CORE`, and `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Dependencies/integration: sources RC/CEC Kconfig before `MEDIA_SUPPORT`, then conditionally includes V4L2, MC, DVB, driver-class, and ancillary-driver Kconfigs; defaults wire high-level device-type selections into core API enablement.
- Risks/study notes: config visibility is intentionally filtered, so missing drivers may be a menu-filter issue rather than build breakage; `MEDIA_SUPPORT_FILTER` materially changes what users see and what core pieces default on.

## `sources/bpf-next/drivers/media/Makefile`
- Purpose: build orchestration for media subsystem objects and subtree ordering.
- Important symbols/config: unconditional `obj-y` ordering for `i2c/`, `tuners/`, `rc/`, common/platform/pci/usb/mmc/firewire/spi/test-drivers; conditional links for `mc/`, `v4l2-core/`, `dvb-core/`, `cec/`, `radio/`.
- Dependencies/integration: ordering matters, especially I2C before other drivers and RC before media drivers; `CONFIG_MEDIA_CONTROLLER`, `CONFIG_VIDEO_DEV`, `CONFIG_DVB_CORE`, `CONFIG_CEC_CORE` drive inclusion.
- Risks/study notes: this file encodes link-order assumptions; changing subtree order can break builtin-driver probe dependencies or symbol availability.

## `sources/bpf-next/drivers/media/cec/Kconfig`
- Purpose: CEC-specific configuration layer defining the core feature flags and driver menu.
- Important symbols/config: hidden core toggles `CEC_CORE`, `CEC_NOTIFIER`, `CEC_PIN`; user-visible `MEDIA_CEC_RC`, `CEC_PIN_ERROR_INJ`, and `MEDIA_CEC_SUPPORT`.
- Dependencies/integration: `MEDIA_CEC_RC` ties CEC events into RC only when `CEC_CORE` and `RC_CORE` are compatible; driver submenus are sourced only when `MEDIA_CEC_SUPPORT` is enabled.
- Risks/study notes: `CEC_CORE` itself is not directly user-prompted here; it is selected by individual drivers. RC integration and pin error injection are optional feature slices on top of the same core.

## `sources/bpf-next/drivers/media/cec/Makefile`
- Purpose: top-level build aggregator for CEC subsystem.
- Important symbols/config: always descends into `core/`, `i2c/`, `platform/`, `usb/` via `obj-y`.
- Dependencies/integration: actual object generation inside subdirs remains controlled by their local `obj-$(CONFIG_...)` logic and top-level `CONFIG_CEC_CORE` inclusion from `drivers/media/Makefile`.
- Risks/study notes: unconditional subtree descent means “empty” directories are expected to self-filter via their own Makefiles/Kconfig.

## `sources/bpf-next/drivers/media/cec/core/Makefile`
- Purpose: builds the CEC core module/library object set.
- Important symbols/config: base `cec-objs := cec-core.o cec-adap.o cec-api.o`; optional additions `cec-notifier.o`, `cec-pin.o`, `cec-pin-error-inj.o`; final target `cec.o` behind `CONFIG_CEC_CORE`.
- Dependencies/integration: `CONFIG_CEC_NOTIFIER`, `CONFIG_CEC_PIN`, and `CONFIG_CEC_PIN_ERROR_INJ` extend the core with connector-notification and software pin-engine functionality.
- Risks/study notes: pin error injection is a compile-time augmentation of the same core object, not a separate driver.

## `sources/bpf-next/drivers/media/cec/core/cec-adap.c`
- Purpose: main CEC adapter runtime engine: event/message queueing, transmit state machine, reply matching, logical-address claiming, physical-address/configuration changes, and high-level protocol auto-responses.
- Important symbols: queue helpers `cec_queue_event_fh`, `cec_queue_msg_fh`, `cec_queue_msg_monitor`, thread entry `cec_thread_func`, completion/cancel paths `cec_data_completed`/`cec_data_cancel`, RX/TX entry points `cec_received_msg_ts` and `cec_transmit_done_ts`, configuration flow `cec_claim_log_addrs`/`cec_config_thread_func`, and mode/reference helpers `cec_monitor_all_cnt_inc/dec`, `cec_monitor_pin_cnt_inc/dec`.
- Dependencies/integration: uses `struct cec_adapter`/`cec_fh` internals from `cec-priv.h`, DRM EDID/connector helpers, CEC op helpers from media headers, wakequeues/completions/kthreads, and optional RC integration in `cec_receive_notify`.
- Risks: heavy concurrency around `adap->lock`, per-filehandle locks, delayed work, and kthread wakeups; queue overflow deliberately drops old entries and sets loss events; reply matching and auto-abort behavior are protocol-sensitive and easy regression points.
- Study notes: this file defines the core control plane. Trace `cec_transmit_msg_fh` -> `cec_thread_func` -> driver `adap_transmit` -> `cec_transmit_done_ts`, and `cec_received_msg_ts` -> reply matching -> `cec_receive_notify` for end-to-end behavior.

## `sources/bpf-next/drivers/media/cec/core/cec-api.c`
- Purpose: character-device userspace API layer implementing poll/ioctl/open/release and per-filehandle queues/modes.
- Important symbols: `cec_poll`, `cec_ioctl`, `cec_open`, `cec_release`, mode helpers `cec_g_mode`/`cec_s_mode`, and ioctl backends for caps/physical address/logical addresses/connector info/transmit/receive/event dequeue.
- Dependencies/integration: sits on top of adapter internals from `cec-priv.h`, exposes `cec_devnode_fops` used by `cec-core.c`, and coordinates exclusive initiator/follower semantics with the core adapter state.
- Risks: user-copy boundaries, blocking waits, and lifetime rules around pending transmits are critical; `cec_release` intentionally detaches pending xfers instead of canceling all driver-side work synchronously.
- Study notes: busy-policy is centralized in `cec_is_busy`; monitor modes require capabilities and privilege checks; initial state/HPD/5V events are queued during open.

## `sources/bpf-next/drivers/media/cec/core/cec-core.c`
- Purpose: subsystem bootstrap and adapter/devnode lifecycle management.
- Important symbols: `cec_allocate_adapter`, `cec_register_adapter`, `cec_unregister_adapter`, `cec_delete_adapter`, `cec_devnode_register`, `cec_devnode_unregister`, module params `cec_debug` and `debug_phys_addr`, plus init/exit hooks creating the CEC bus and chrdev region.
- Dependencies/integration: bridges adapter objects to Linux device/core infrastructure, RC subsystem registration, debugfs, notifier teardown, and the `cec_thread_func` worker from `cec-adap.c`.
- Risks: split lifetime between adapter allocation, devnode registration, and release callback is subtle; unregister path forcibly invalidates physical/logical addresses and disables hardware through the normal adapter API.
- Study notes: this is the ownership hub. Successful `cec_register_adapter()` changes cleanup expectations: callers should unregister, not directly delete.

## `sources/bpf-next/drivers/media/cec/core/cec-notifier.c`
- Purpose: connector/HDMI-side notifier registry that propagates connector info and physical-address changes between HDMI providers and CEC adapters.
- Important symbols: `struct cec_notifier`, global notifier list, `cec_notifier_conn_register/unregister`, `cec_notifier_cec_adap_register/unregister`, `cec_notifier_set_phys_addr`, `cec_notifier_set_phys_addr_from_edid`, and `cec_notifier_parse_hdmi_phandle`.
- Dependencies/integration: uses `kref`, device-tree phandles, optional I2C/OF lookup, DRM EDID parsing, and calls into adapter APIs like `cec_s_phys_addr` and `cec_s_conn_info`.
- Risks: matching is by `(hdmi_dev, port_name)` tuple, so wrong connector naming silently misroutes notifications; lock ordering is simple but shared mutable state (`cec_adap`, `phys_addr`, `conn_info`) spans two subsystems.
- Study notes: drivers with separate HDMI and CEC blocks generally register both sides against the same notifier object to synchronize connector metadata.

## `sources/bpf-next/drivers/media/cec/core/cec-pin-error-inj.c`
- Purpose: parses and reports debugfs-configurable fault injection for the software CEC pin engine.
- Important symbols: `struct cec_error_inj_cmd`, command table `cec_error_inj_cmds`, selectors `cec_pin_rx_error_inj`/`cec_pin_tx_error_inj`, parser `cec_pin_error_inj_parse_line`, and status dumper `cec_pin_error_inj_show`.
- Dependencies/integration: operates on `struct cec_pin` fields declared in `cec-pin-priv.h`; wired into debugfs via `cec-core.c` and `cec-pin.c` when `CONFIG_CEC_PIN_ERROR_INJ` is enabled.
- Risks: parser correctness matters because mode bits and argument positions are packed into shared arrays; a visible bug is that `tx-custom-high-usecs` stores into `tx_glitch_high_usecs`, which looks suspicious from the prompt alone.
- Study notes: commands distinguish per-opcode and wildcard injection, once/always/toggle modes, and bit-position arguments for timing/protocol corruption.

## `sources/bpf-next/drivers/media/cec/core/cec-pin-priv.h`
- Purpose: internal header for the software pin-level CEC implementation and error-injection support.
- Important symbols: pin op wrappers `call_pin_op`/`call_void_pin_op`, full `enum cec_pin_state`, error injection bitfield layout/constants, ring-buffer/event constants, and `struct cec_pin`.
- Dependencies/integration: builds on public `media/cec-pin.h`; consumed by `cec-pin.c` and `cec-pin-error-inj.c`; linked back to adapter state through `pin->adap`.
- Risks/study notes: `struct cec_pin` carries both timing-critical state machine variables and deferred-work accounting; understanding state transitions and packed error bitfields here is necessary before reading `cec-pin.c`.

## `sources/bpf-next/drivers/media/cec/core/cec-pin.c`
- Purpose: software CEC bus implementation over generic pin ops, including transmit/receive timing state machine, optional IRQ-assisted monitoring, glitch/error injection, and adapter glue.
- Important symbols: timing constants, `states[]` metadata, low/high/read helpers, RX/TX error injection helpers, state handlers `cec_pin_tx_states` and `cec_pin_rx_states`, hrtimer callback `cec_pin_timer`, worker thread `cec_pin_thread_func`, adapter ops (`cec_pin_adap_*`), and `cec_pin_allocate_adapter`.
- Dependencies/integration: depends on `cec-pin-priv.h`, hrtimers, kthreads, adapter callbacks into `cec-adap.c` (`cec_received_msg_ts`, `cec_transmit_attempt_done_ts`, pin-event queueing), and optional driver-provided GPIO-like pin ops.
- Risks: microsecond timing, state transitions, and IRQ/timer handoff are highly fragile; monitor-pin sampling changes timer cadence; many paths purposely manipulate line state and inject malformed timings.
- Study notes: this is effectively a software PHY. Follow `cec_pin_adap_transmit` -> timer state machine -> worker thread completion to see how a driver using `cec_pin_allocate_adapter` delegates bus protocol entirely to the core.

## `sources/bpf-next/drivers/media/cec/core/cec-priv.h`
- Purpose: small internal header exposing shared adapter-core helpers/prototypes.
- Important symbols: logging macro `dprintk`, guarded adapter op wrappers `call_op`/`call_void_op`, `to_cec_adapter`, `msg_is_raw`, and forward declarations for cross-file APIs.
- Dependencies/integration: central include for core `.c` files; wraps adapter op calls to automatically suppress access after devnode unregister.
- Risks/study notes: many core files rely on `call_op` semantics returning `0` when an op is absent or adapter is unregistered; that behavior influences error handling paths.

## `sources/bpf-next/drivers/media/cec/i2c/Kconfig`
- Purpose: exposes I2C-backed CEC controller drivers.
- Important symbols/config: `CEC_CH7322` and `CEC_NXP_TDA9950`.
- Dependencies/integration: both require `I2C`; CH7322 selects regmap support and `CEC_CORE`; TDA9950 selects `CEC_NOTIFIER` and `CEC_CORE`, and defaults on with `DRM_I2C_NXP_TDA998X`.
- Risks/study notes: driver selection pulls in CEC core implicitly; TDA9950’s default can surprise builds that already enable the matching DRM encoder.

## `sources/bpf-next/drivers/media/cec/i2c/Makefile`
- Purpose: builds I2C CEC controller drivers.
- Important symbols/config: `obj-$(CONFIG_CEC_CH7322) += ch7322.o`, `obj-$(CONFIG_CEC_NXP_TDA9950) += tda9950.o`.
- Dependencies/integration: subordinate to the CEC subtree Makefile and top-level `CONFIG_CEC_CORE`.
- Risks/study notes: no special ordering beyond config gating.

## `sources/bpf-next/drivers/media/cec/i2c/ch7322.c`
- Purpose: regmap-based driver for the Chrontel CH7322 CEC controller.
- Important symbols: large register/bitfield map, `struct ch7322`, device I/O helpers `ch7322_send_message`/`ch7322_receive_message`, interrupt path `ch7322_irq`, physical-address updater `ch7322_phys_addr`, adapter ops, DMI-based connector matching, and `probe/remove`.
- Dependencies/integration: uses `cec_allocate_adapter`/`cec_register_adapter`, regmap over I2C, threaded IRQs, optional `cec_notifier_cec_adap_register`, and reports RX/TX completion through CEC core callbacks.
- Risks: TX completion semantics are hardware-specific and inverted for polls/broadcasts via `tx_flags`; no explicit unregister of notifier is shown in remove, so cleanup relies on `cec_unregister_adapter` paths only if registration succeeded earlier; DMI connector matching is best-effort and platform-fragile.
- Study notes: this driver sets `adap_controls_phys_addr = true`, so the device owns physical-address discovery from hardware instead of using notifier-provided PA updates.

## `sources/bpf-next/drivers/media/cec/i2c/tda9950.c`
- Purpose: driver for NXP TDA9950 / TDA998x-integrated CEC block using mailbox-like multi-byte I2C transactions.
- Important symbols: register/protocol enums, `struct tda9950_priv`, contiguous transfer helpers `tda9950_write_range`/`tda9950_read_range`, IRQ handler `tda9950_irq`, adapter ops for transmit/logical-address/enable, glue hooks for TDA998x integration, and `probe/remove`.
- Dependencies/integration: requires plain I2C functionality, IRQ, CEC notifier registration, and optional platform glue callbacks; uses `cec_allocate_adapter`, `cec_register_adapter`, `cec_transmit_done`, and `cec_received_msg`.
- Risks: mailbox protocol requires single-transaction I2C accesses; driver assumes firmware/hardware retries and maps them to `CEC_TX_STATUS_MAX_RETRIES`; release path warns if the command processor stays busy, implying shared-IRQ stability concerns.
- Study notes: unlike CH7322, this driver exposes connector info via notifier and uses CEC core for physical-address updates rather than hardware-owned PA control.

## `sources/bpf-next/drivers/media/cec/platform/Kconfig`
- Purpose: configuration menu for platform/SoC/backplane CEC drivers.
- Important symbols/config: `CEC_CROS_EC`, `CEC_MESON_AO`, `CEC_MESON_G12A_AO`, `CEC_GPIO`, `CEC_SAMSUNG_S5P`, `CEC_STI`, `CEC_STM32`, `CEC_TEGRA`, `CEC_SECO`, and `CEC_SECO_RC`.
- Dependencies/integration: selects `CEC_CORE` for all drivers, often `CEC_NOTIFIER`; `CEC_GPIO` additionally selects `CEC_PIN` and GPIO support.
- Risks/study notes: many entries are `ARCH_* || COMPILE_TEST`, so build coverage can extend beyond native platforms; `CEC_GPIO` depends on preemption or test builds because software timing is sensitive.

## `sources/bpf-next/drivers/media/cec/platform/Makefile`
- Purpose: build orchestration for platform CEC drivers.
- Important symbols/config: config-gated subdirs plus unconditional `obj-y += meson/`.
- Dependencies/integration: alphabetical listing is explicitly requested; meson subtree self-filters with its own `obj-$(CONFIG_...)` rules.
- Risks/study notes: unconditional descent into `meson/` mirrors the broader media/CEC build pattern.

## `sources/bpf-next/drivers/media/cec/platform/cec-gpio/Makefile`
- Purpose: builds the generic GPIO-backed CEC driver.
- Important symbols/config: `obj-$(CONFIG_CEC_GPIO) += cec-gpio.o`.
- Dependencies/integration: paired with `CONFIG_CEC_GPIO`, which also selects the software pin core.
- Risks/study notes: simple config gate only.

## `sources/bpf-next/drivers/media/cec/platform/cec-gpio/cec-gpio.c`
- Purpose: generic GPIO-based CEC adapter driver that delegates CEC protocol timing to the software pin core and optionally reports HPD/5V pin changes.
- Important symbols: `struct cec_gpio`, pin ops `cec_gpio_read/high/low`, IRQ handlers for CEC/HPD/5V, `cec_gpio_pin_ops`, and `probe/remove`.
- Dependencies/integration: uses GPIO descriptors, IRQs, `cec_pin_allocate_adapter`, notifier phandle lookup via `cec_notifier_parse_hdmi_phandle`, and pin event helpers `cec_queue_pin_hpd_event`, `cec_queue_pin_5v_event`, `cec_pin_changed`.
- Risks: open-drain line handling depends on `cec_is_low` software state; HPD/5V timestamps are captured in top halves and consumed in threaded handlers; correctness relies on `cec-pin.c` for timing and arbitration.
- Study notes: if HDMI phandle lookup fails permanently, the driver falls back to exposing `CEC_CAP_PHYS_ADDR`, meaning userspace/core can set PA directly.

## `sources/bpf-next/drivers/media/cec/platform/cros-ec/Makefile`
- Purpose: builds the ChromeOS EC-backed CEC platform driver.
- Important symbols/config: `obj-$(CONFIG_CEC_CROS_EC) += cros-ec-cec.o`.
- Dependencies/integration: enabled by `CONFIG_CEC_CROS_EC`.
- Risks/study notes: no special build logic beyond config gating.

## `sources/bpf-next/drivers/media/cec/platform/cros-ec/cros-ec-cec.c`
- Purpose: CEC driver for ChromeOS Embedded Controller, with support for one or multiple EC-managed CEC ports and EC event-driven RX/TX completion.
- Important symbols: `struct cros_ec_cec_port`, `struct cros_ec_cec`, event handlers `handle_cec_message`/`handle_cec_event`, EC command wrappers for log addr/transmit/enable, DMI HDMI connector mapping, per-port init `cros_ec_cec_init_port`, and platform `probe/remove`.
- Dependencies/integration: depends on ChromeOS EC host commands/events, uses `cec_allocate_adapter`/`cec_register_adapter`, notifier registration per port, blocking notifier chain registration on the EC device, and optional suspend wake handling.
- Risks: port/connector mapping is DMI-table driven and must align with EC-reported port order; old firmware compatibility paths assume single-port behavior; partial probe failure requires unregistering already-registered ports correctly.
- Study notes: TX retries are handled by EC firmware, so the driver reports NACK failures with `CEC_TX_STATUS_MAX_RETRIES` to stop the core from retrying again.

## `sources/bpf-next/drivers/media/cec/platform/meson/Makefile`
- Purpose: builds Meson platform CEC drivers.
- Important symbols/config: `obj-$(CONFIG_CEC_MESON_AO) += ao-cec.o`, `obj-$(CONFIG_CEC_MESON_G12A_AO) += ao-cec-g12a.o`.
- Dependencies/integration: local Meson subtree target selection only; actual source files are outside the provided prompt.
- Risks/study notes: this file only establishes config-to-object mapping; behavior must be studied in the corresponding driver sources, not inferable here.
