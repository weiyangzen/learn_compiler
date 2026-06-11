## `sources/bpf-next/sound/core/oss/pcm_oss.c`
- Purpose: ALSA PCM-to-OSS emulation layer. It exposes OSS-style `dsp` device semantics and ioctls on top of ALSA PCM substreams, including open/release, parameter negotiation, read/write, poll, mmap, trigger control, and `/proc` setup overrides.
- Important symbols/configuration: module params `dsp_map`, `adsp_map`, `nonblock_open`; OSS/ALSA format translators `snd_pcm_oss_format_from()` and `snd_pcm_oss_format_to()`; hw-param helpers (`snd_pcm_hw_param_*`, interval refinement, `choose_rate()`); runtime state in `runtime->oss.*`; optional plugin path under `CONFIG_SND_PCM_OSS_PLUGINS`; procfs tuning under `CONFIG_SND_VERBOSE_PROCFS`.
- Dependencies: core ALSA PCM APIs (`snd_pcm_hw_refine`, `snd_pcm_kernel_ioctl`, `snd_pcm_lib_*`, mmap helpers), OSS constants from `<linux/soundcard.h>`, mixer OSS compatibility, and plugin helpers declared in `pcm_plugin.h`. Registration is wired through `snd_pcm_notify` callbacks from core PCM.
- Integration role: this is the OSS front-end for PCM devices. It converts OSS requests into ALSA hw/sw params, manages dual playback/capture substreams in `struct snd_pcm_oss_file`, and registers/unregisters OSS minors via `snd_pcm_oss_notify`.
- Risks: large concurrency surface around `params_lock`, `rw_ref`, mmap/read-write interaction, and open wait queues; extensive user copy paths and legacy ioctl semantics; many state-recovery branches for XRUN/SUSPEND/DRAIN; parameter calculations rely on byte/frame conversions and pow2 rounding, so off-by-one and overflow handling matter.
- Study notes: `snd_pcm_oss_change_params_locked()` is the central path; `snd_pcm_oss_write1()/read1()` implement fragment-buffered OSS semantics; `snd_pcm_oss_ioctl()` is the compatibility map; `snd_pcm_oss_poll()` and `snd_pcm_oss_mmap()` show how OSS readiness and mmap mode differ from normal ALSA behavior.

## `sources/bpf-next/sound/core/oss/pcm_plugin.c`
- Purpose: shared kernel-side PCM plugin framework used by OSS emulation for format/rate/channel/access adaptation between client-visible OSS settings and hardware-supported ALSA settings.
- Important symbols/configuration: `snd_pcm_plugin` lifecycle (`snd_pcm_plugin_build`, `snd_pcm_plugin_free`, `snd_pcm_plug_alloc`); frame-size propagation helpers `calc_dst_frames()` / `calc_src_frames()` and public wrappers `snd_pcm_plug_client_size()` / `snd_pcm_plug_slave_size()`; plugin-chain builder `snd_pcm_plug_format_plugins()`; transfer engines `snd_pcm_plug_write_transfer()` and `snd_pcm_plug_read_transfer()`.
- Dependencies: `pcm_plugin.h` structures and builder prototypes, ALSA format/mask APIs, and plugin-specific builders implemented elsewhere (`*_linear`, `*_mulaw`, `*_rate`, `*_route`, `*_copy`, `*_io`).
- Integration role: `pcm_oss.c` uses this file to decide whether direct hardware access is possible and, if not, construct an ordered transformation chain. It also provides generic channel-buffer setup and area-copy/silence primitives used by specific plugins.
- Risks: buffer sizing and frame conversion are central correctness points; plugin chains differ for playback vs capture; format fallback logic broadens “linear-compatible” masks and then chooses a “best” format heuristically, so behavior depends on mask contents and ordering in `preferred_formats[]`.
- Study notes: `snd_pcm_plug_format_plugins()` encodes the policy order: optional mulaw linearization, channel reduction, resampling, format conversion, channel expansion, then interleave copy. `snd_pcm_area_copy()` / `snd_pcm_area_silence()` are low-level helpers worth tracing because many plugins rely on them.

## `sources/bpf-next/sound/core/oss/pcm_plugin.h`
- Purpose: public interface for the OSS PCM plugin subsystem, defining plugin/channel/format structures, builder APIs, transfer helpers, and debug macro wiring.
- Important symbols/configuration: `struct snd_pcm_plugin`, `struct snd_pcm_plugin_channel`, `struct snd_pcm_plugin_format`; action enum `INIT`/`PREPARE`; builder entry points like `snd_pcm_plugin_build_rate()` and `snd_pcm_plugin_build_route()`; fallback inline stubs when `CONFIG_SND_PCM_OSS_PLUGINS` is disabled.
- Dependencies: ALSA PCM types such as `snd_pcm_format_t`, `snd_pcm_access_t`, `struct snd_pcm_substream`, and `struct snd_pcm_hw_params`.
- Integration role: shared contract between the OSS emulation layer and concrete plugin implementations (`rate.c`, `route.c`, and unavailable plugin files). It also exposes `snd_pcm_oss_write3/read3/writev3/readv3()` used by plugin I/O code.
- Risks: interface is tightly coupled to runtime-owned plugin lists and to frame/area semantics; misuse of `access`, `src_frames`, `dst_frames`, or channel counts can corrupt data flow. The header’s disabled-plugin inline `snd_pcm_plug_slave_format()` returns `int`, unlike the enabled declaration returning `snd_pcm_format_t`, which is compatible in practice but worth noticing.
- Study notes: understand this header before reading plugin implementations; it defines the abstraction boundary and the exact responsibilities of per-plugin `transfer`, frame-mapping, and optional `action` callbacks.

## `sources/bpf-next/sound/core/oss/rate.c`
- Purpose: simple OSS PCM rate-conversion plugin implementing linear interpolation for `S16` audio when source and destination rates differ.
- Important symbols/configuration: fixed-point constants `SHIFT`, `BITS`, `R_MASK`; per-channel history in `struct rate_channel`; plugin-private state in `struct rate_priv` (`pitch`, `pos`, old frame caches, function pointer); transfer kernels `resample_expand()` and `resample_shrink()`.
- Dependencies: plugin framework from `pcm_plugin.h`, ALSA PCM format assumptions, and `snd_pcm_area_silence()` for disabled channels.
- Integration role: instantiated by `snd_pcm_plug_format_plugins()` when sample rates differ. It only accepts equal channel counts and `SNDRV_PCM_FORMAT_S16` on both sides, so upstream logic converts format first if needed.
- Risks: intentionally simple resampler quality; only supports `S16`; stateful interpolation across calls means reset/init paths matter; frame conversion caches (`old_src_frames`, `old_dst_frames`) are optimization-sensitive and could hide sizing bugs if assumptions change.
- Study notes: `snd_pcm_plugin_build_rate()` is the construction entry point; `rate_src_frames()` and `rate_dst_frames()` define how buffer requirements propagate through the chain; transfer code operates directly on `signed short` samples with per-channel stepping.

## `sources/bpf-next/sound/core/oss/route.c`
- Purpose: minimal channel-routing plugin for channel reduction/expansion without sample format or rate conversion.
- Important symbols/configuration: `route_transfer()`; helpers `zero_areas()` and `copy_area()`; builder `snd_pcm_plugin_build_route()`.
- Dependencies: plugin framework plus area-copy/silence helpers from `pcm_plugin.c`.
- Integration role: used by `snd_pcm_plug_format_plugins()` before and/or after rate/format conversion to shrink or expand channel count. Logic is simple: mono source fans out to all destinations; otherwise channels are copied positionally and extra destinations are silenced.
- Risks: no arbitrary routing matrix or mixing; reduction just truncates extra source channels, expansion mostly duplicates/silences. That is sufficient for OSS compatibility but lossy compared with richer routing.
- Study notes: this file is intentionally small; it shows the simplest valid plugin implementation using the shared `transfer` contract.

## `sources/bpf-next/sound/core/pcm.c`
- Purpose: mid-level ALSA PCM core managing PCM device objects, substream creation/teardown, registration, control ioctls, procfs/sysfs exposure, suspend handling, and OSS notification hooks.
- Important symbols/configuration: global lists `snd_pcm_devices` and `snd_pcm_notify_list`; control ioctl handler `snd_pcm_control_ioctl()`; creation APIs `snd_pcm_new()`, `snd_pcm_new_internal()`, `snd_pcm_new_stream()`; attach/detach paths `snd_pcm_attach_substream()` / `snd_pcm_detach_substream()`; device callbacks `snd_pcm_dev_register()`, `snd_pcm_dev_disconnect()`, `snd_pcm_dev_free()`.
- Dependencies: ALSA core/device/control/timer/info subsystems, procfs and sysfs helpers, and optional OSS integration via `snd_pcm_notify()`.
- Integration role: foundational object model for everything else in this manifest. `pcm_oss.c` plugs into the notifier list; compat and DMA helpers assume runtime/substream structures initialized here; proc readers expose both normal ALSA state and OSS overlay state.
- Risks: hot path for object lifecycle and synchronization. Registration ordering, substream busy selection, half-duplex checks, runtime allocation, disconnect behavior, and procfs visibility all interact with user space and driver callbacks. Any refcount or wakeup mistake here propagates widely.
- Study notes: read `snd_pcm_new_stream()` for substream topology, `snd_pcm_attach_substream()` for open-time runtime allocation, and `snd_pcm_dev_disconnect()` for teardown semantics under device removal. The procfs readers also document which runtime fields are considered externally observable.

## `sources/bpf-next/sound/core/pcm_compat.c`
- Purpose: 32-bit compatibility ioctl translation layer for the PCM userspace ABI, included from native PCM ioctl handling.
- Important symbols/configuration: compat struct definitions (`snd_pcm_hw_params32`, `snd_pcm_sw_params32`, `snd_pcm_channel_info32`, `compat_snd_pcm_status64`, transfer structs); compat handlers for delay/rewind/forward/xfer/status/hw/sw params; special handling for x32 ABI and buggy historical sync-ptr layout.
- Dependencies: core PCM ioctl helpers not shown here (`snd_pcm_common_ioctl`, `snd_pcm_status_user32`, `snd_pcm_hw_params`, `recalculate_boundary`, `pcm_lib_apply_appl_ptr`, etc.), plus Linux compat pointer helpers.
- Integration role: preserves ioctl ABI across 32-bit user space on 64-bit kernels. It copies, reshapes, bounds-fixes, and returns PCM state in layouts expected by legacy applications and special ABIs.
- Risks: ABI code is layout-sensitive and difficult to change safely. Boundary recalculation, pointer remapping for vectored I/O, x32 special cases, and the old `sync_ptr` padding bug are all compatibility traps. Errors here break existing binaries rather than source builds.
- Study notes: `snd_pcm_ioctl_compat()` is the dispatch map; `snd_pcm_ioctl_hw_params_compat()` and `snd_pcm_ioctl_sync_ptr_buggy()` are the most ABI-sensitive parts; note that compat mode disables old mmap status/control usage via `pcm_file->no_compat_mmap = 1`.

## `sources/bpf-next/sound/core/pcm_dmaengine.c`
- Purpose: reusable helper layer for DMAengine-backed ALSA PCM drivers, covering channel setup, slave-config derivation, trigger/pointer helpers, and runtime hw-param refinement from DMA capabilities.
- Important symbols/configuration: runtime private state `struct dmaengine_pcm_runtime_data`; exported helpers `snd_hwparams_to_dma_slave_config()`, `snd_dmaengine_pcm_set_config_from_dai_data()`, `snd_dmaengine_pcm_trigger()`, `snd_dmaengine_pcm_pointer()`, `snd_dmaengine_pcm_open()/close()`, `snd_dmaengine_pcm_refine_runtime_hwparams()`.
- Dependencies: Linux DMAengine API, ASoC DMA data (`struct snd_dmaengine_dai_dma_data`), and ALSA PCM runtime/hw-constraint helpers.
- Integration role: bridges generic ALSA PCM callbacks and DMAengine cyclic transfers. Drivers can use it to avoid duplicating common trigger/pointer/open/close code and to constrain supported sample formats based on DMA bus-width capability.
- Risks: pointer accuracy depends on DMA residue reporting; the deprecated `pointer_no_residue` shows why. Pause/resume behavior depends on DMA capabilities. Format refinement assumes physical widths map cleanly to DMA bus widths, and packed DAI mode intentionally skips format restriction.
- Study notes: `dmaengine_pcm_prepare_and_submit()` is the core start path; `snd_dmaengine_pcm_refine_runtime_hwparams()` is important when debugging “format advertised but DMA corrupts it” issues.

## `sources/bpf-next/sound/core/pcm_drm_eld.c`
- Purpose: HDMI/DisplayPort ELD parsing and ALSA hw-constraint helpers that limit PCM rates/channels based on sink-reported capabilities, plus debug/proc formatting utilities.
- Important symbols/configuration: SAD bit masks and rate tables; `snd_pcm_hw_constraint_eld()` with rules `eld_limit_rates()` and `eld_limit_channels()`; ELD parser `snd_parse_eld()`; debug/display helpers `snd_show_eld()` and `snd_print_eld_info()`.
- Dependencies: DRM ELD/EDID helpers (`drm_eld_sad()`, `drm_eld_sad_count()`), HDMI audio coding enums, ALSA hw-rule APIs, and procfs/debug infrastructure.
- Integration role: connects DRM sink metadata to ALSA runtime constraints so HDMI/DP PCM streams expose only supported channel/rate combinations. It also converts raw ELD bytes into a parsed structure for drivers and diagnostics.
- Risks: parser explicitly treats input as potentially “totally rubbish”; many branches exist to reject malformed lengths and unexpected coding types. Constraint logic compresses some compressed-format rate semantics into rate-family masks, so understanding those transformations matters when debugging HDMI capability mismatches.
- Study notes: `sad_rate_mask()` and `sad_max_channels()` encode the policy mapping from HDMI coding types to ALSA constraints; `snd_parse_eld()` is the authoritative validation path before showing or constraining anything.

## `sources/bpf-next/sound/core/pcm_iec958.c`
- Purpose: helper functions for constructing and filling IEC958 consumer channel-status bytes from PCM runtime or hw_params.
- Important symbols/configuration: `snd_pcm_create_iec958_consumer_default()` seeds unspecified/default status bytes; `fill_iec958_consumer()` maps sample rate and sample width to AES3 status bits; wrapper APIs exist for both `struct snd_pcm_runtime` and `struct snd_pcm_hw_params`.
- Dependencies: IEC958/AES bit definitions from `sound/asoundef.h`, ALSA PCM runtime and hw_params accessors.
- Integration role: small utility layer for drivers emitting IEC958/SPDIF-like streams. It lets drivers create a default status buffer, then fill in runtime-dependent fields consistently.
- Risks: only known rates and widths are accepted; unsupported values return `-EINVAL`. Width handling treats 32-bit samples as 24-bit word length for channel-status purposes, which is intentional but easy to miss.
- Study notes: the default/fill split is useful: callers can create a standards-compliant base, then overwrite unspecified bits if hardware needs custom values.
