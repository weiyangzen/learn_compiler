## `sources/bpf-next/sound/core/control_compat.c`
- Purpose: 32-bit and x32 compat ioctl translation for ALSA control API; this file is included from `control.c`, not built standalone.
- Important symbols: `snd_ctl_elem_list32`, `snd_ctl_elem_info32`, `snd_ctl_elem_value32`, optional `snd_ctl_elem_value_x32`; dispatch entrypoint `snd_ctl_ioctl_compat()`.
- Key behavior: translates user ABI layouts, converts compat pointers with `compat_ptr()`, calls native helpers like `snd_ctl_elem_list()`, `snd_ctl_elem_info()`, `snd_ctl_elem_read()/write()`, and wraps control add/replace.
- Dependencies/integration: relies on `snd_card`, `snd_ctl_file`, power management (`snd_power_ref_and_wait()`), control lookup (`snd_ctl_find_id()`), and extension hook list `snd_control_compat_ioctls`.
- Risks: ABI correctness is entirely layout-sensitive; `get_elem_size()` rejects unknown element types; indirect value access is explicitly unsupported here (`indirect` must be zero); x32 gets separate read/write structs because 64-bit alignment differs.
- Study notes: `get_ctl_type()` fetches runtime element type/count under `controls_rwsem`; read/write path first copies user value into native `snd_ctl_elem_value`, then copies the possibly modified result back.

## `sources/bpf-next/sound/core/control_led.c`
- Purpose: maps selected ALSA controls to LED triggers and exposes runtime attachment/mode control through sysfs.
- Important symbols: `struct snd_ctl_led`, `struct snd_ctl_led_card`, `struct snd_ctl_led_ctl`; modes `MODE_FOLLOW_MUTE`, `MODE_FOLLOW_ROUTE`, `MODE_OFF`, `MODE_ON`; static LED set currently covers `speaker` and `mic`.
- Integration: registers a control-layer listener via `snd_ctl_register_layer()`, consumes control notifications (`ADD`, `INFO`, `VALUE`, `REMOVE`), and drives `led_trigger_event()` on `audio-mute` / `audio-micmute`.
- Sysfs surface: per-LED `mode` and `brightness`; per-card attach/detach/reset/list interfaces. `set_led_id()` parses text control identifiers like `numid=`, `iface=`, `name=`, `index=`.
- Concurrency/risk: global state is protected by `snd_ctl_led_mutex`; control lookup/update also touches `card->controls_rwsem`. `mode_store()` silently accepts unrecognized strings by returning `count` without changing mode.
- Study notes: routing state is aggregated across all tracked controls in a group; `snd_ctl_led_set_state()` can lazily add a control into the tracked list the first time it sees a matching notification.

## `sources/bpf-next/sound/core/control_trace.h`
- Purpose: defines one tracepoint, `snd_ctl_put`, for control write/result visibility.
- Important symbols: `TRACE_EVENT(snd_ctl_put)` records control identity (`numid`, `name`, `index`, `device`, `subdevice`), logical interface name, card number, and expected vs actual values.
- Integration: standard ftrace trace header pattern with `TRACE_INCLUDE_PATH .`, `TRACE_INCLUDE_FILE control_trace`, and trailing `<trace/define_trace.h>`.
- Dependencies: uses kernel tracepoint API and `uapi/sound/asound.h` types.
- Risks: the printed line is diagnostic-only; callers must provide stable `id`/`iname` data at trace call time.
- Study notes: `TP_printk()` labels the event as `"success"` or `"fail"` by comparing `expected` and `actual`, so it is aimed at control `put` result auditing rather than generic state dumps.

## `sources/bpf-next/sound/core/ctljack.c`
- Purpose: helper to create/read/report simple card-level jack-detection kcontrols.
- Important symbols: template `jack_detect_kctl`, constructor `snd_kctl_jack_new()`, reporter `snd_kctl_jack_report()`.
- Integration: builds `SNDRV_CTL_ELEM_IFACE_CARD` read-only boolean controls, auto-generating names with `" Jack"` suffix unless already present.
- Key behavior: `get_available_index()` scans existing controls via `snd_ctl_find_id()` to avoid name/index collisions; report path updates `kctl->private_value` and emits `snd_ctl_notify(...VALUE...)`.
- Risks: state is stored in `private_value`, so this is only suitable for simple boolean jack presence, not richer payloads.
- Study notes: this file is a thin bridge used by the higher-level jack abstraction in `jack.c`.

## `sources/bpf-next/sound/core/device.c`
- Purpose: generic per-card device lifecycle manager for ALSA subdevices/components.
- Important symbols: `snd_device_new()`, `snd_device_register()`, `snd_device_disconnect()`, `snd_device_free()`, plus `*_all()` bulk helpers.
- Key behavior: devices are stored in `card->devices` sorted by `enum snd_device_type`; registration runs forward, disconnect/free run reverse to preserve teardown order.
- Integration: each device is keyed by its `device_data` pointer and uses callback table `struct snd_device_ops` (`dev_register`, `dev_disconnect`, `dev_free`).
- Risks: `device_data` identity must be unique and stable; freeing/removing unknown devices only logs debug output, so callers must track lifecycle carefully.
- Study notes: `snd_device_free_all()` intentionally skips `SNDRV_DEV_CONTROL` and `SNDRV_DEV_LOWLEVEL` on the first reverse pass, then frees remaining entries on a second pass.

## `sources/bpf-next/sound/core/hrtimer.c`
- Purpose: implements an ALSA global timer backend on top of kernel `hrtimer`.
- Important symbols: `struct snd_hrtimer`, callback `snd_hrtimer_callback()`, backend ops `hrtimer_hw`, module init/exit registering `SNDRV_TIMER_GLOBAL_HRTIMER`.
- Integration: creates a global timer via `snd_timer_global_new()` / `snd_timer_global_register()`, exposes auto/work flags, and uses `t->sticks * resolution` as the period.
- Key behavior: callback snapshots `t->sticks` under `t->lock`, computes drift with `ktime_sub()`, converts late time into extra ticks, calls `snd_timer_interrupt()`, then rearms if still running.
- Risks: `resolution = hrtimer_resolution` drives tick math; if `ticks * resolution` is large, arithmetic depends on the native timer types staying valid. `in_callback` suppresses start/stop races during close.
- Study notes: this is a module-level backend, not per-card logic; `mytimer` stores the registered singleton for module exit.

## `sources/bpf-next/sound/core/hwdep.c`
- Purpose: ALSA hardware-dependent character device layer, including file ops, control ioctls, registration, and optional procfs info.
- Important symbols: `snd_hwdep_new()`, file ops `snd_hwdep_f_ops`, per-card control ioctl hook `snd_hwdep_control_ioctl()`, device callbacks `snd_hwdep_dev_*`.
- Integration: each `snd_hwdep` is also an `snd_device`; registration adds it to global `snd_hwdep_devices` and calls `snd_register_device()` for `SNDRV_DEVICE_TYPE_HWDEP`. Optional OSS emulation can register an OSS minor too.
- File semantics: open path enforces optional exclusivity, supports blocking retry on `-EAGAIN`, tracks open files through `snd_card_file_add()`, and forwards `read/write/ioctl/mmap/poll` to driver-supplied ops.
- Compat/config: includes `hwdep_compat.c` under `CONFIG_COMPAT`; proc entry `hwdep` exists under `CONFIG_SND_PROC_FS`; init registers control ioctl handlers with both native and compat paths.
- Risks: global list is protected by `register_mutex`; open/release also use per-instance `open_mutex` and wait queue. Driver callbacks are trusted for user memory and DSP image handling.

## `sources/bpf-next/sound/core/hwdep_compat.c`
- Purpose: 32-bit compat wrapper for hwdep DSP image loading.
- Important symbols: `struct snd_hwdep_dsp_image32`, `snd_hwdep_dsp_load_compat()`, compat dispatcher `snd_hwdep_ioctl_compat()`.
- Key behavior: copies the fixed header fields, converts 32-bit user pointer with `compat_ptr()`, then reuses native `snd_hwdep_dsp_load()`.
- Integration: native `PVERSION`, `INFO`, and `DSP_STATUS` ioctls are forwarded directly to `snd_hwdep_ioctl()` with compat-adjusted pointer; only `DSP_LOAD` needs a distinct 32-bit ABI command.
- Risks: structure layout must stay ABI-compatible; only visible fields are translated, so future format changes need a matching compat update.
- Study notes: this file is textually included from `hwdep.c`, mirroring the `control_compat.c` pattern.

## `sources/bpf-next/sound/core/info.c`
- Purpose: core `/proc/asound` infrastructure for ALSA text/data info entries, card subtrees, and proc-backed callbacks.
- Important symbols: roots `snd_proc_root`, `snd_seq_root`, optional `snd_oss_root`; entry constructors `snd_info_create_*_entry()`, lifecycle `snd_info_register()` / `snd_info_free_entry()`, card helpers `snd_info_card_*()`.
- File ops: separate binary-style proc ops (`snd_info_entry_operations`) and seq/text ops (`snd_info_text_entry_ops`); open allocates `snd_info_private_data`, pins module ref, and optionally uses entry-specific `open/release`.
- Integration: initialization creates `/proc/asound`, optional `oss` and `seq` subdirs, then registers version/minor/card info producers. Card registration also creates `cardN` subdirs plus an optional symlink from `card->id`.
- Risks: entry lifetime is mutex-sensitive (`info_mutex`, per-entry `access`); text writes buffer up to 16 KiB before deferred `c.text.write()` on release. Reserved-name filtering prevents collisions with fixed proc nodes.
- Study notes: `snd_info_get_line()` and `snd_info_get_str()` are utility parsers used by writable proc entries elsewhere, notably OSS mixer remapping.

## `sources/bpf-next/sound/core/info_oss.c`
- Purpose: OSS-emulation-facing `/proc/asound/oss/sndstat` support plus per-card/device string registry.
- Important symbols: `snd_oss_info_register()`, `snd_sndstat_proc_read()`, `snd_info_minor_register()`.
- Integration: stores strings in `snd_sndstat_strings[SNDRV_CARDS][SNDRV_OSS_INFO_DEV_COUNT]` under a mutex, then renders OSS-style status text including kernel version and card/device summaries.
- Dependencies: calls `snd_card_info_read_oss()` and uses `snd_oss_root` from the proc framework.
- Risks: registry entries are replaced by duplicating caller strings; unregistering is represented by `string == NULL`. The output is informational only and reflects the current string table, not dynamic probing.
- Study notes: despite the function name, `snd_info_minor_register()` here specifically installs the `sndstat` proc node for OSS emulation.

## `sources/bpf-next/sound/core/init.c`
- Purpose: central ALSA card lifecycle code: allocation, slot assignment, registration, disconnection, file tracking, power-wait helpers, sysfs attributes, and final free.
- Important symbols: `snd_card_new()`, `snd_devm_card_new()`, `snd_card_register()`, `snd_card_disconnect()`, `snd_card_free()`, `snd_card_file_add()/remove()`, `snd_power_ref_and_wait()`.
- Integration: owns global card tables `snd_cards[]` and `snd_cards_lock`, allocates `card_dev`, creates control and proc roots, registers all `snd_device`s, and exposes sysfs `id` / `number`.
- Hot-unplug model: open ALSA files are tracked in `card->files_list`; disconnect swaps their `f_op` to `snd_shutdown_f_ops`, wakes sleepers, disconnects devices, removes proc/debugfs/sysfs visibility, and waits for refs to drain before final free.
- Risks: slot selection depends on module `slots[]` policy and `snd_ecards_limit`; ID uniqueness is enforced under `snd_card_mutex`, with fallback generation from names. Correct refcounting on `card_dev` is critical because file tracking and delayed free both rely on it.
- Study notes: this file ties together most other core pieces; many subsystems register themselves as `snd_device`s so `snd_card_register()` / disconnect / free become the single ordering point.

## `sources/bpf-next/sound/core/isadma.c`
- Purpose: ISA DMA helper wrappers plus a devres-managed DMA request helper.
- Important symbols: `snd_dma_program()`, `snd_dma_disable()`, `snd_dma_pointer()`, `snd_devm_request_dma()`.
- Integration: thin wrappers around legacy ISA DMA API (`claim_dma_lock`, `disable_dma`, `set_dma_*`, `get_dma_residue`, `free_dma`).
- Key behavior: `snd_dma_pointer()` double-reads residue when `isa_dma_bridge_buggy` is set to reduce rollover races and returns the consumed offset within the buffer.
- Risks: only relevant to ISA/legacy hardware; correctness depends on external DMA programming mode and transfer size. Debug build warns if residue exceeds buffer size.
- Study notes: `snd_devm_request_dma()` adds automatic teardown via devres by disabling and freeing the DMA channel on device unbind.

## `sources/bpf-next/sound/core/jack.c`
- Purpose: higher-level jack abstraction combining ALSA kcontrols, optional input-device reporting, snd_device lifecycle, and optional debugfs event injection.
- Important symbols: `struct snd_jack`, internal `struct snd_jack_kctl`, constructors `snd_jack_new()` / `snd_jack_add_new_kctl()`, reporters `snd_jack_report()` and `snd_jack_set_key()`.
- Integration: uses `ctljack.c` helpers to build kcontrols, optionally allocates/registers an input device for switch/key events, and registers itself as `SNDRV_DEV_JACK`.
- Debug/config: `CONFIG_SND_JACK_INPUT_DEV` enables input reporting; `CONFIG_SND_JACK_INJECTION_DEBUG` adds per-jack debugfs knobs (`sw_inject_enable`, `jackin_inject`, status/mask/type views).
- Risks: debug injection can suppress normal hardware reporting for masked bits while enabled; list ownership is split between jack and kcontrol private free callbacks. Registration order matters because `snd_jack_set_key()` warns if called after input device registration.
- Study notes: `snd_jack_report()` caches hardware state, fans out to all associated kcontrols with their individual mask bits, then reports the remaining bits to the input subsystem.

## `sources/bpf-next/sound/core/memalloc.c`
- Purpose: generic ALSA DMA/memory allocator framework covering contiguous pages, vmalloc, coherent DMA, noncontiguous DMA, noncoherent DMA, write-combined memory, IRAM pools, and SG fallbacks.
- Important symbols: `struct snd_malloc_ops`, entrypoints `snd_dma_alloc_dir_pages()`, `snd_dma_alloc_pages_fallback()`, `snd_dma_free_pages()`, `snd_dma_buffer_mmap()`, `snd_dma_buffer_sync()`, `snd_sgbuf_get_*()`.
- Integration: allocator dispatch is driven by `dmab->dev.type` into `snd_dma_ops[]`; several backends depend on `CONFIG_HAS_DMA`, `CONFIG_SND_DMA_SGBUF`, `CONFIG_GENERIC_ALLOCATOR`, and x86 WC helpers.
- Key behavior: allocates page-aligned sizes, stores backend-specific state in `dmab->private_data`, supports devres-managed allocations, and provides address/page/chunk queries for non-linear buffers.
- Risks: backend behavior varies substantially by type and architecture. Visible bug risk: `snd_dma_wc_alloc()` frees `dmab->area` on DMA map failure even though the freshly allocated pointer is held in local `p`, not yet stored by the caller.
- Study notes: the SG fallback path manually assembles page arrays, SG tables, DMA mapping, and a vmap; the noncontiguous backend adds explicit CPU/device sync hooks when `dma_need_sync()` says they are required.

## `sources/bpf-next/sound/core/memory.c`
- Purpose: helpers for copying between user/iov_iter buffers and MMIO space.
- Important symbols: `copy_to_user_fromio()`, `copy_to_iter_fromio()`, `copy_from_user_toio()`, `copy_from_iter_toio()`.
- Integration: wraps `import_ubuf()` plus iterator helpers so ALSA code can handle user-space and iterator-based I/O uniformly.
- Architecture behavior: on `__i386__` and `CONFIG_SPARC32`, the code directly casts MMIO pointers into generic copy helpers; elsewhere it stages through a 256-byte stack buffer with `memcpy_{from,to}io()`.
- Risks: callers must pass valid MMIO mappings and count sizes; partial iterator copies are treated as failure by the user-facing wrappers.
- Study notes: these are low-level utility routines, likely used by PCM and device-specific drivers needing safe MMIO/user transfers.

## `sources/bpf-next/sound/core/misc.c`
- Purpose: assorted helpers: resource release, PCI quirk lookup, and deferred async-signal delivery wrappers.
- Important symbols: `release_and_free_resource()`, `snd_pci_quirk_lookup_id()`, `snd_pci_quirk_lookup()`, `snd_fasync_helper()`, `snd_kill_fasync()`, `snd_fasync_free()`.
- Integration: PCI helpers are compiled only with `CONFIG_PCI`; fasync helpers wrap kernel `fasync_helper()` / `kill_fasync()` with a global workqueue-based deferral scheme.
- Key behavior: deferred signaling stores pending signal/poll data in `struct snd_fasync`, queues work on `snd_fasync_work`, and performs `kill_fasync()` outside the original caller’s locking context.
- Risks: all fasync instances share one global list and one work item, so ordering is coarse-grained. Callers must use `snd_fasync_free()` on release or the wrapper object leaks.
- Study notes: the stated reason for the deferred design is deadlock avoidance around `tasklist_lock` and related locking inside `kill_fasync()`.

## `sources/bpf-next/sound/core/oss/Makefile`
- Purpose: Kbuild wiring for ALSA OSS emulation objects under `sound/core/oss`.
- Important symbols/config: `snd-mixer-oss-y := mixer_oss.o`; `snd-pcm-oss-y := pcm_oss.o`; optional plugin objects gated by `CONFIG_SND_PCM_OSS_PLUGINS`.
- Integration: `obj-$(CONFIG_SND_MIXER_OSS)` builds `snd-mixer-oss`; `obj-$(CONFIG_SND_PCM_OSS)` builds `snd-pcm-oss`.
- Risks: plugin sources like `copy.o`, `linear.o`, `mulaw.o`, `rate.o`, `route.o` are only linked when PCM OSS plugins are enabled.
- Study notes: this file is the build-time map for the OSS compatibility subset visible in this work item.

## `sources/bpf-next/sound/core/oss/copy.c`
- Purpose: trivial PCM plugin that copies samples unchanged between identical source/destination formats.
- Important symbols: `copy_transfer()`, `snd_pcm_plugin_build_copy()`.
- Integration: depends on the OSS PCM plugin framework (`pcm_plugin.h`) and generic channel helpers like `snd_pcm_area_copy()` / `snd_pcm_area_silence()`.
- Key behavior: validates byte-aligned channel areas, preserves disabled-channel semantics, and copies per channel for the frame count.
- Risks: builder rejects any format/rate/channel mismatch; this is a strict identity transform, not a fallback coercion layer.
- Study notes: useful as the simplest plugin stage and as a reference for channel-area iteration patterns used by more complex converters.

## `sources/bpf-next/sound/core/oss/io.c`
- Purpose: OSS PCM plugin endpoint that bridges plugin channel buffers to actual `snd_pcm_oss_*` read/write operations.
- Important symbols: transfer callbacks `io_playback_transfer()` / `io_capture_transfer()`, `io_src_channels()`, builder `snd_pcm_plugin_build_io()`.
- Integration: wraps interleaved I/O via `snd_pcm_oss_write3/read3` and noninterleaved I/O via vector forms `writev3/readv3`; derives runtime format from `snd_pcm_hw_params`.
- Key behavior: for noninterleaved mode, `plugin->extra_data` stores a per-channel pointer array passed to the OSS readv/writev helpers.
- Risks: builder assumes the plugin framework allocated `sizeof(void *) * channels` extra space; bad access mode or invalid `plug/params` immediately returns `-ENXIO`.
- Study notes: playback interleaved mode installs `client_channels = io_src_channels()` so client buffers are marked wanted at the plugin boundary.

## `sources/bpf-next/sound/core/oss/linear.c`
- Purpose: PCM plugin for linear PCM format conversion, covering width, endian, and signedness adjustments.
- Important symbols: `struct linear_priv`, `do_convert()`, `linear_transfer()`, `init_data()`, builder `snd_pcm_plugin_build_linear()`.
- Integration: uses `snd_pcm_plugin_build()` infrastructure and channel area iteration from the OSS plugin layer.
- Key behavior: conversion stages through a temporary `u32`, calculates source/destination byte offsets and copy widths, optionally `swab32()`s, and flips sign bits when source and destination signedness differ.
- Risks: only supports linear formats with identical rate and channel count; correctness depends on accurate physical width and endian metadata from ALSA format helpers.
- Study notes: the offset math handles awkward packed/unpacked widths, including copying a narrower source into a wider destination or vice versa.

## `sources/bpf-next/sound/core/oss/mixer_oss.c`
- Purpose: large OSS mixer emulation layer that exposes `/dev/mixer` semantics over ALSA controls and supports runtime proc-based remapping.
- Important symbols: file ops `snd_mixer_oss_f_ops`, ioctl core `snd_mixer_oss_ioctl1()`, dynamic control mapping structures `struct snd_mixer_oss`, `struct snd_mixer_oss_slot`, internal `struct slot`, build helpers `snd_mixer_oss_build_*()`, notify hook `snd_mixer_oss_notify_handler()`.
- Integration: opens through OSS minor lookup, tracks files via `snd_card_file_add()`, installs/uninstalls through the global `snd_mixer_oss_notify_callback`, and optionally publishes `/proc/asound/cardX/oss_mixer`.
- Key behavior: translates OSS ioctls for info/devmask/stereo/recmask/caps/recsrc/volume, converts 0..100 OSS levels to ALSA integer ranges, and maps logical OSS mixer channels onto ALSA control names like `"PCM Playback Volume"` or `"Capture Source"`.
- Risks: mapping is heuristic and name-based; runtime proc remapping can override defaults. Control accesses run under `controls_rwsem` and bail out on `card->shutdown`, so disappearance during hot-unplug is expected.
- Study notes: capture-source handling supports both exclusive enumerated `"Capture Source"` controls and per-channel capture switch/route controls.

## `sources/bpf-next/sound/core/oss/mulaw.c`
- Purpose: PCM plugin for µ-law <-> linear PCM conversion.
- Important symbols: codec primitives `linear2ulaw()` / `ulaw2linear()`, `struct mulaw_priv`, encode/decode workers, builder `snd_pcm_plugin_build_mulaw()`.
- Integration: plugs into the OSS PCM plugin framework; chooses direction based on whether source or destination format is `SNDRV_PCM_FORMAT_MU_LAW`.
- Key behavior: converts through signed 16-bit samples, with helper logic to adapt between native linear sample layout and the intermediate s16 representation, including endian and signedness fixes.
- Risks: builder only accepts unchanged rate/channel count and requires the non-µ-law side to be linear PCM. Conversion loops assume byte-aligned channel area metadata.
- Study notes: `init_data()` contains the native-format packing rules, including the special-case offset behavior for formats like 24-bit samples stored in larger containers.
