## `sources/bpf-next/sound/core/timer.c`
Purpose: ALSA timer core: timer object/instance lifecycle, master/slave linking, interrupt scheduling, `/dev/snd/timer` userspace API, proc exposure, built-in system timer, and optional userspace-driven timers.

Important symbols/configuration:
- Module params `timer_limit` and `timer_tstamp_monotonic`; aliases for timer chardev.
- Core lists: `snd_timer_list`, `snd_timer_slave_list`, `snd_timer_master_list`.
- Key types: `snd_timer_user`, `snd_timer_status32/64`, optional `snd_utimer`.
- Core APIs: `snd_timer_instance_new/free`, `snd_timer_open/close`, `snd_timer_start/stop/continue/pause`, `snd_timer_interrupt`, `snd_timer_new`, `snd_timer_notify`.
- Built-in system timer backend: `snd_timer_system` with `snd_timer_s_start/stop/close`.
- Userspace ioctl dispatch: `__snd_timer_user_ioctl`, plus read/poll/fasync file ops.
- `CONFIG_SND_UTIMER` adds `SNDRV_TIMER_IOCTL_CREATE` and anon-inode-backed trigger FDs.

Dependencies/integration:
- Depends on ALSA core/card/device registration, timer/raw control/info infrastructure, Linux workqueues, timers, locking, anon inodes, IDA, module autoload.
- `timer_compat.c` is included as compat ioctl support when `CONFIG_COMPAT`.
- Exports many symbols consumed by other ALSA drivers, including loopback/timer-backed devices.

Integration role:
- Central timing abstraction for ALSA PCM/MIDI/control users and timer-backed drivers.
- Supports both hardware timers and software/system timers, plus slave/master propagation and event callbacks.
- Userspace ABI is split between legacy read queue and timestamped event queue formats.

Risks:
- Heavy concurrency surface: `register_mutex`, `timer->lock`, `slave_active_lock`, user queue locks, workqueue callbacks.
- `snd_timer_close_locked()` busy-waits on `SNDRV_TIMER_IFLG_CALLBACK` with `udelay(10)`.
- User queue overflow is lossy by design (`overrun++`).
- Start validation rejects very small effective periods (`resolution * ticks < 100000` ns), which is a behavior constraint callers must account for.
- Slave/master relinking mutates shared lists and instance counts; correctness depends on lock discipline.

Study notes:
- Trace control flow through `snd_timer_open` -> `snd_timer_start*` -> `snd_timer_interrupt` -> callback queues -> userspace read/ioctl paths.
- The split between fast callbacks (`ack_list_head`) and deferred callbacks (`sack_list_head` via workqueue) is important for latency/locking behavior.
- Userspace ABI details worth noting: `STATUS32/64`, `TREAD` mode selection, `NEXT_DEVICE`, `GINFO/GPARAMS/GSTATUS`, and optional `CREATE`.

## `sources/bpf-next/sound/core/timer_compat.c`
Purpose: 32-bit compat ioctl wrapper for the ALSA timer userspace API.

Important symbols/configuration:
- Compat structs `snd_timer_gparams32` and `snd_timer_info32`; `gparams32` is `__packed` to stabilize 32-bit layout/alignment.
- Compat helpers: `snd_timer_user_gparams_compat`, `snd_timer_user_info_compat`.
- Compat dispatcher: `__snd_timer_user_ioctl_compat`, wrapped by `snd_timer_user_ioctl_compat` under `tu->ioctl_lock`.

Dependencies/integration:
- Included directly from `timer.c`, not built as a standalone TU.
- Reuses `timer_set_gparams`, `snd_timer_user_status32/64`, and `__snd_timer_user_ioctl`.

Integration role:
- Preserves 32-bit userspace ABI on 64-bit kernels by translating a small set of layout-sensitive ioctls while forwarding layout-compatible ones.

Risks:
- `snd_timer_user_info_compat()` copies `t->hw.resolution` directly, unlike mainline info paths that may call `snd_timer_hw_resolution()`, so dynamic-resolution devices can expose different values here.
- Compat correctness depends on shared constants using the same ioctl numbers with different struct layouts.

Study notes:
- Compare which ioctls are forwarded unchanged versus translated; the translated ones are exactly the layout-sensitive cases.
- This file is tightly coupled to private types from `timer.c`, especially `snd_timer_user` and status structs.

## `sources/bpf-next/sound/core/ump.c`
Purpose: ALSA Universal MIDI Packet core: UMP endpoint/block management, rawmidi integration, stream-message parsing, endpoint discovery, optional sequencer hookup, and optional legacy rawmidi bridging.

Important symbols/configuration:
- Endpoint lifecycle: `snd_ump_endpoint_new`, `snd_ump_parse_endpoint`, `snd_ump_receive`, `snd_ump_transmit`.
- Block lifecycle: `snd_ump_block_new`, `snd_ump_update_group_attrs`.
- Stream-message handlers: `ump_handle_ep_info_msg`, `ump_handle_device_info_msg`, `ump_handle_ep_name_msg`, `ump_handle_product_id_msg`, `ump_handle_stream_cfg_msg`, `ump_handle_fb_info_msg`, `ump_handle_fb_name_msg`.
- Request/response path: `ump_request_open`, `ump_req_msg`, `create_block_from_fb_info`.
- Optional legacy support under `CONFIG_SND_UMP_LEGACY_RAWMIDI`: `snd_ump_attach_legacy_rawmidi`, conversion helpers, legacy naming/mapping/open/close.

Dependencies/integration:
- Built atop ALSA rawmidi, optional sequencer device registration, proc info, and conversion helpers from `ump_convert.c`.
- Uses UMP metadata and parsing macros/types from `sound/ump.h` and `sound/ump_convert.h`.

Integration role:
- Provides the kernel-side abstraction for MIDI 2.0/UMP devices while still allowing legacy MIDI 1.0 rawmidi exposure when configured.
- Discovery logic actively queries endpoints for EP info, device info, names, protocol, and function blocks.

Risks:
- `snd_ump_receive()` assumes input is CPU-native-endian UMP words; drivers must normalize before calling.
- Parsing/discovery is synchronous and timeout-based (`wait_event_timeout(..., 500ms)`), so non-responsive devices degrade to `-ENODEV`.
- Static-block endpoints intentionally suppress later FB updates; dynamic devices rely on change-detection logic.
- Legacy bridging adds shared state across group mappings, per-group converters, and additional rawmidi open paths.

Study notes:
- The most important flow is `snd_ump_parse_endpoint()` plus `ump_handle_stream_msg()`.
- Group attributes are derived from function blocks, not raw packets directly.
- The core rawmidi device is UMP-native; the legacy rawmidi device is an optional compatibility layer.

## `sources/bpf-next/sound/core/ump_convert.c`
Purpose: Stateless/scoped helpers for converting between UMP packets and legacy MIDI 1.0 byte streams.

Important symbols/configuration:
- Scaling helpers: `downscale_*`, `upscale_*` convert 7/14/16/32-bit controller/value widths.
- UMP -> legacy: `snd_ump_convert_from_ump` with helpers for system, MIDI1 CV, MIDI2 CV, and SysEx7.
- Legacy -> UMP: `snd_ump_convert_to_ump`, driven by `do_convert_to_ump`, with SysEx accumulation and RPN/NRPN/bank state in `ump_cvt_to_ump_bank`.

Dependencies/integration:
- Consumed by `ump.c` legacy rawmidi support.
- Depends on UMP message layout macros/unions from ALSA UMP headers.

Integration role:
- Bridges ABI and protocol differences between MIDI 2.0/UMP transport and byte-stream rawmidi clients.

Risks:
- Conversion is intentionally lossy in MIDI2 -> MIDI1 cases because high-resolution data is downscaled.
- RPN/NRPN assembly is stateful across bytes; malformed or partial controller sequences can yield dropped or delayed translated messages.
- SysEx conversion only handles UMP 7-bit data packets in the shown logic.

Study notes:
- Program change with bank select and RPN/NRPN translation are the most nuanced paths.
- The return value is byte size of completed output; zero often means “state updated, no full packet yet,” not necessarily an error.

## `sources/bpf-next/sound/core/vmaster.c`
Purpose: Virtual master ALSA control implementation that fans a single master value across multiple follower mixer controls.

Important symbols/configuration:
- Data structures: `link_master`, `link_follower`, `link_ctl_info`.
- Public APIs: `_snd_ctl_add_follower`, `snd_ctl_add_followers`, `snd_ctl_make_virtual_master`, `snd_ctl_add_vmaster_hook`, `snd_ctl_sync_vmaster`, `snd_ctl_apply_vmaster_followers`.
- Master callbacks: `master_info/get/put`.
- Follower wrappers: `follower_info/get/put`, `follower_tlv_cmd`, `follower_free`.

Dependencies/integration:
- Built on ALSA control core and TLV metadata.
- Wraps existing `snd_kcontrol` instances by replacing their callbacks while preserving originals in `link_follower.follower`.

Integration role:
- Lets drivers expose one logical master volume/switch over multiple underlying controls without altering follower implementations.

Risks:
- Assumes followers are homogeneous enough for shared master semantics; code does not validate cross-follower compatibility beyond what callbacks return at runtime.
- Integer attenuation logic assumes master max corresponds to 0 dB.
- Follower restoration in `master_free()` copies back saved `snd_kcontrol` state; correctness depends on that snapshot remaining valid.

Study notes:
- `sync_followers()` is the key behavior: read follower with old master, then reapply through follower `put` under the new master.
- Only mono master is modeled even when followers have up to two channels.

## `sources/bpf-next/sound/drivers/Kconfig`
Purpose: Kconfig definitions for generic ALSA sound drivers and supporting libraries.

Important symbols/configuration:
- Library configs: `SND_MPU401_UART`, `SND_OPL3_LIB`, `SND_OPL4_LIB`, `SND_VX_LIB`, `SND_AC97_CODEC`, `SND_OPL3_LIB_SEQ`, `SND_OPL4_LIB_SEQ`.
- Generic driver menu `SND_DRIVERS` and individual drivers like `SND_DUMMY`, `SND_ALOOP`, `SND_PCMTEST`, `SND_VIRMIDI`, `SND_MTPAV`, `SND_MTS64`, `SND_SERIAL_U16550`, `SND_SERIAL_GENERIC`, `SND_MPU401`, `SND_PORTMAN2X4`.
- AC97 power-save tuning: `SND_AC97_POWER_SAVE`, `SND_AC97_POWER_SAVE_DEFAULT`.

Dependencies/integration:
- Encodes dependency/select relationships into ALSA core features such as `SND_PCM`, `SND_TIMER`, `SND_RAWMIDI`, `SND_SEQUENCER`.
- Build activation maps directly to objects in `sound/drivers/Makefile` and subdirectory makefiles.

Integration role:
- Defines which generic/testing/virtual drivers and helper libraries are available in a kernel build, and what subsystems they pull in.

Risks:
- `select` chains can force-in substantial ALSA subsystems.
- Help text documents user-visible runtime behavior, especially for `SND_PCSP`, `SND_ALOOP`, and AC97 power save.

Study notes:
- For this subset, `SND_ALOOP`, `SND_DUMMY`, `SND_MPU401`, and `SND_MPU401_UART` are the directly relevant toggles.
- `SND_ALOOP` explicitly selects `SND_TIMER`, matching its code-level dependence on ALSA timers.

## `sources/bpf-next/sound/drivers/Makefile`
Purpose: Kbuild object map for generic ALSA drivers.

Important symbols/configuration:
- Composite module object lists like `snd-aloop-y := aloop.o`, `snd-dummy-y := dummy.o`, `snd-virmidi-y := virmidi.o`.
- `obj-$(CONFIG_...)` lines bind Kconfig symbols to built modules/objects.
- Subdirectories `opl3/`, `opl4/`, `mpu401/`, `vx/`, `pcsp/` are entered under `CONFIG_SND`.

Dependencies/integration:
- Consumes Kconfig selections from `sound/drivers/Kconfig`.
- Delegates MPU-401 sub-build logic to `sound/drivers/mpu401/Makefile`.

Integration role:
- Pure build glue; establishes module composition and top-level object inclusion.

Risks:
- Minimal logic here; correctness is mainly about matching symbol names to Kconfig and file layout.

Study notes:
- The presence of `snd-aloop`, `snd-dummy`, and the `mpu401/` subdir aligns exactly with the code files in this manifest.

## `sources/bpf-next/sound/drivers/aloop.c`
Purpose: ALSA loopback soundcard driver providing paired playback/capture PCM devices, with either jiffies-based timing or an external ALSA timer source.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, `pcm_substreams`, `pcm_notify`, `timer_source`.
- Core structs: `loopback`, `loopback_cable`, `loopback_pcm`, `loopback_setup`, `loopback_ops`.
- Timer backends:
  - Jiffies backend via `loopback_jiffies_timer_*`.
  - ALSA timer backend via `loopback_snd_timer_*`, using `snd_timer_instance`.
- PCM ops: `loopback_open/close`, `loopback_prepare`, `loopback_trigger`, `loopback_pointer`.
- Mixer/control plane: “PCM Rate Shift 100000”, “PCM Notify”, read-only slave status/format/rate/channels/access controls.
- Proc/debug hooks: per-cable proc entries and writable `timer_source`.

Dependencies/integration:
- Depends on ALSA PCM/control/info/timer core and platform-device registration.
- External timer mode integrates directly with `sound/core/timer.c` via `snd_timer_open/start/stop/close` and timer callbacks.

Integration role:
- Virtual PCM endpoint for loopback/testing/synchronization; can slave timing to another ALSA timer source rather than local jiffies.
- Maintains paired “cables” connecting playback on one side to capture on the other.

Risks:
- Complex locking across `cable_lock`, `cable->lock`, and ALSA timer locks; comments explicitly document deadlock avoidance.
- Format/rate/channel/access mismatches can force capture stop or return errors depending on side/state.
- External timer mode requires loopback period size to match timer card resolution; mismatch leads to XRUN handling.
- Buffer copy logic branches for interleaved vs non-interleaved access and draining state; these are key correctness hot spots.

Study notes:
- Understand the two timing modes separately first; they share PCM ops but differ substantially in state progression.
- `loopback_check_format()`, `copy_play_buf()`, and `loopback_snd_timer_period_elapsed()` are the most behavior-dense functions.

## `sources/bpf-next/sound/drivers/dummy.c`
Purpose: Dummy ALSA soundcard driver for testing, exposing configurable PCM devices, a synthetic mixer, optional fake DMA buffers, and timer-backed period progression.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, `model`, `pcm_devs`, `pcm_substreams`, `mixer_volume_level_min/max`, `fake_buffer`, optional `hrtimer`.
- Models: `model_emu10k1`, `model_rme9652`, `model_ice1712`, `model_uda1341`, `model_ac97`, `model_ca0106`.
- Timer abstraction: `dummy_timer_ops` with system-timer backend and optional hrtimer backend.
- PCM ops: `dummy_pcm_open/close`, `dummy_pcm_prepare`, `dummy_pcm_trigger`, `dummy_pcm_pointer`, optional fake-buffer `copy/fill_silence/page`.
- Mixer controls: volume and capture-switch controls, plus `External I/O Box` toggling CD control active state.
- Optional proc debug interface under `CONFIG_SND_DEBUG && CONFIG_SND_PROC_FS`.

Dependencies/integration:
- Depends on ALSA PCM/control/rawmidi/info core, Linux timer/hrtimer/platform-device support.
- Built as a generic testing driver from the `sound/drivers` menu.

Integration role:
- Provides a no-hardware ALSA endpoint for exercising PCM and mixer paths, with several hardware-shape presets and timer choices.

Risks:
- `fake_buffer` mode bypasses real backing storage and relies on stub copy/silence/page behavior; useful for testing but unlike hardware-backed flows.
- The capture-switch change calculation in `snd_dummy_capsrc_put()` uses `&&` rather than `||`, so single-channel changes may not report a change bit.
- Hrtimer stop path avoids cancel when callback is running; behavior depends on callback/trigger interplay.

Study notes:
- Separate “driver personality” concerns (model constraints, mixer controls) from “time progression” concerns (systimer vs hrtimer).
- The proc writer can mutate `snd_pcm_hardware` fields live in debug builds, which is notable for testing behavior.

## `sources/bpf-next/sound/drivers/mpu401/Makefile`
Purpose: Kbuild mapping for generic MPU-401 support.

Important symbols/configuration:
- `snd-mpu401-y := mpu401.o`
- `snd-mpu401-uart-y := mpu401_uart.o`
- `obj-$(CONFIG_SND_MPU401_UART)` builds the UART helper module/object.
- `obj-$(CONFIG_SND_MPU401)` builds the generic driver.

Dependencies/integration:
- Mirrors `SND_MPU401` and `SND_MPU401_UART` from Kconfig.
- Splits board-level probe code (`mpu401.c`) from UART transport/core implementation (`mpu401_uart.c`).

Integration role:
- Build glue for the MPU-401 driver stack.

Risks:
- None beyond normal Kbuild symbol/object alignment.

Study notes:
- The split strongly suggests `mpu401.c` is discovery/wiring and `mpu401_uart.c` is reusable transport logic.

## `sources/bpf-next/sound/drivers/mpu401/mpu401.c`
Purpose: Generic MPU-401 UART board driver: module parameters, platform/PnP probing, and creation/registration of an MPU-401 rawmidi device.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, optional `pnp`, `port`, `irq`, `uart_enter`.
- Core creation path: `snd_mpu401_create()` -> `snd_mpu401_uart_new(...)`.
- Probe paths:
  - Platform: `snd_mpu401_probe`.
  - PnP: `snd_mpu401_pnp`, `snd_mpu401_pnp_probe`.
- Global device tracking: `platform_devices[]`, `snd_mpu401_devices`, `pnp_registered`.

Dependencies/integration:
- Depends on ALSA card core and the reusable UART transport in `mpu401_uart.c`.
- Uses Linux platform driver and optional PnP subsystem.

Integration role:
- Front-end wrapper that turns user-selected I/O resources or PnP-discovered resources into an ALSA rawmidi device.

Risks:
- Refuses `SNDRV_AUTO_PORT` / `SNDRV_AUTO_IRQ` in platform path; caller must specify or disable IRQ explicitly.
- `uart_enter` is accepted but marked obsolete.
- PnP path mutates global `port[]` and `irq[]` arrays based on discovered resources.

Study notes:
- Most substantive device behavior is delegated to `snd_mpu401_uart_new`; this file is mainly resource discovery and card registration.
- The first-card default index is excluded (`-2` array initializer), which matters for autoload behavior.

## `sources/bpf-next/sound/drivers/mpu401/mpu401_uart.c`
Purpose: Reusable MPU-401 UART-mode transport implementation for ALSA rawmidi, including port/MMIO accessors, interrupt/polling input/output handling, reset/command flow, and rawmidi open/trigger hooks.

Important symbols/configuration:
- Access helpers/macros: `snd_mpu401_input_avail`, `snd_mpu401_output_ready`, `mpu401_*_{port,mmio}`.
- Command/reset path: `snd_mpu401_uart_cmd`, `snd_mpu401_do_reset`.
- IRQ/timer paths: `snd_mpu401_uart_interrupt`, `snd_mpu401_uart_interrupt_tx`, timer fallback `snd_mpu401_uart_timer`, `snd_mpu401_uart_add_timer/remove_timer`.
- Rawmidi hooks: input/output `open`, `close`, `trigger`; data paths `snd_mpu401_uart_input_read`, `snd_mpu401_uart_output_write`.
- Exported constructor: `snd_mpu401_uart_new`.

Dependencies/integration:
- Consumed by `mpu401.c` and potentially other ALSA drivers needing MPU-401 UART transport.
- Depends on ALSA rawmidi core, IRQ/timer/resource APIs, and hardware constants/macros from `sound/mpu401.h`.

Integration role:
- Implements actual UART-mode MIDI byte transport, with polling fallback when no IRQ is available or TX IRQ support is absent.

Risks:
- Hardware interaction is polling-heavy; comments explicitly warn against expecting strong performance.
- Command/ack/reset sequences use timeouts and can fail noisily on marginal hardware.
- Timer-based fallback re-arms every jiffy and multiplexes input/output polling; latency and CPU overhead are inherent tradeoffs.
- Output path depends on repeated FIFO-ready polling and rawmidi transmit peek/ack sequencing.

Study notes:
- The key abstraction is `struct snd_mpu401`: this file fills its method table, locking, timer, and rawmidi callbacks.
- Understand the distinction between true IRQ-driven operation and `MPU401_INFO_USE_TIMER` polling fallback; many behavior branches hinge on that.
