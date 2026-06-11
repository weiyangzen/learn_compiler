## `sources/bpf-next/sound/hda/core/hdmi_chmap.c`
- Purpose: HDMI/CEA channel-allocation and ALSA channel-map glue for HD-audio HDMI pins; selects CEA `CA` values, programs HDMI slot/channel mapping, and exposes user-facing ALSA chmap controls.
- Important symbols: `enum cea_speaker_placement`, `eld_speaker_allocation_bits[]`, `hdmi_channel_mapping[][]`, ordered `channel_allocations[]`, conversion helpers `snd_hdac_chmap_to_spk_mask()`, `snd_hdac_spk_to_chmap()`, allocation selectors `hdmi_channel_allocation_spk_alloc_blk()` and `hdmi_manual_channel_allocation()`.
- Dependencies/config: Uses HDA verbs such as `AC_VERB_SET_HDMI_CHAN_SLOT`/`GET_HDMI_CHAN_SLOT`, ALSA chmap control APIs, and `struct hdac_chmap` ops hooks. `init_channel_allocations()` must run before allocation lookup; `snd_hdac_register_chmap_ops()` wires that up.
- Integration role: Called by HDMI codec/pin logic to derive `CA`, set converter channel count, program pin slot mapping, and advertise/remap channel maps via `snd_hdac_add_chmap_ctls()`.
- Risks: Table-driven logic is order-sensitive; comments explicitly note multiple candidates can map to the wrong `CA`. `hdmi_channel_mapping[ca][1] == 0` lazily mutates a global mapping table, so correctness depends on valid `ca` and single canonical generation path. Manual chmap path silently skips unassigned channels.
- Study notes: Follow the two-step translation `ELD spk_alloc -> spk_mask -> CA`, then the reverse mapping via `to_cea_slot()`/`from_cea_slot()`. The control `put` path only allows changes in early PCM states and validates with optional driver hooks.

## `sources/bpf-next/sound/hda/core/i915.c`
- Purpose: Intel GPU audio-component binding helpers between HD-audio core and i915/xe display drivers, plus Haswell/Broadwell BCLK reprogramming.
- Important symbols: module param `gpu_bind`, `snd_hdac_i915_set_bclk()`, `connectivity_check()`, `i915_component_master_match()`, `i915_gfx_present()`, `snd_hdac_i915_init()`.
- Dependencies/config: Tied to PCI topology, `struct drm_audio_component`, `sound/hda_i915.h`, `video_firmware_drivers_only()`, and controller-generation macros like `HDA_CONTROLLER_IS_HSW`.
- Integration role: Before binding audio component, code checks policy (`gpu_bind`, `nomodeset`) and physical reachability of display and HDA devices; on HSW/BDW, `snd_hdac_i915_set_bclk()` rewrites `HSW_EM4/EM5` from current CDCLK.
- Risks: Binding is topology-heuristic and denylist-driven; unexpected PCI layouts or new platforms may bypass valid devices. BCLK programming hardcodes CDCLK cases and defaults 450 MHz if unknown.
- Study notes: `snd_hdac_i915_init()` is mostly a guarded wrapper around `snd_hdac_acomp_init()` with deferred-probe handling when the audio component exists but ops are not ready.

## `sources/bpf-next/sound/hda/core/intel-dsp-config.c`
- Purpose: Policy engine for choosing Intel audio stack mode (`legacy`, `SST`, `SOF`, `AVS`) from PCI/ACPI identity, DMI quirks, NHLT DMIC data, and SoundWire presence.
- Important symbols: module param `dsp_driver`; flag bits `FLAG_SST`, `FLAG_SOF`, `FLAG_*_ONLY_IF_DMIC`, `FLAG_*_ONLY_IF_SOUNDWIRE`; large `config_table[]` and `acpi_config_table[]`; probe entry points `snd_intel_dsp_driver_probe()` and `snd_intel_acpi_dsp_driver_probe()`.
- Dependencies/config: Heavy compile-time gating with `IS_ENABLED(CONFIG_...)`; runtime uses ACPI presence checks, NHLT parsing (`intel_nhlt_*`), SoundWire ACPI scan, DMI matching, PCI class codes, and codec HID matching (`essx_83x6`).
- Integration role: Central selection point consumed by Intel audio drivers before binding a concrete implementation. Table order is explicitly authoritative: first matching entry wins.
- Risks: Behavior is highly quirk-table dependent; adding a new device often means inserting in the correct position rather than appending. Fallbacks differ by build (`CONFIG_SND_HDA_INTEL`) and by PCI class, so misclassified hardware can land on legacy unexpectedly.
- Study notes: The codec-HID path is stricter than “ACPI device exists”: it also requires NHLT SSP/I2S endpoints. SOF/SST conditional flags are resolved after the table match, not during lookup.

## `sources/bpf-next/sound/hda/core/intel-nhlt.c`
- Purpose: ACPI NHLT table helpers for Intel audio: acquisition/release, DMIC geometry discovery, endpoint/type queries, SSP masks, SSP MCLK parsing, and endpoint-blob lookup.
- Important symbols: `intel_nhlt_init()/free()`, `intel_nhlt_get_dmic_geo()`, `intel_nhlt_has_endpoint_type()`, `intel_nhlt_ssp_endpoint_mask()`, `intel_nhlt_ssp_mclk_mask()`, `intel_nhlt_get_endpoint_blob()`, `intel_nhlt_ssp_device_type()`.
- Dependencies/config: Depends on ACPI NHLT layout structs and low-level buffer walking using endpoint `length` and format-config `size` fields; parses multiple SSP blob versions via fixed sizes/offsets.
- Integration role: Shared metadata service for higher-level Intel DSP config and machine-driver decisions, especially DMIC presence, SSP routing, and per-format vendor blobs.
- Risks: Table walking trusts embedded lengths/sizes after only minimal checks; malformed firmware can still produce `-EINVAL` or partial interpretation. `intel_nhlt_ssp_mclk_mask()` rejects anything other than exactly one MCLK bit.
- Study notes: The DMIC blob matcher intentionally ignores `vbps` for 32-bit DMIC formats because firmware tables disagree between 24 and 32 valid bits while the hardware format is effectively the same.

## `sources/bpf-next/sound/hda/core/intel-sdw-acpi.c`
- Purpose: ACPI namespace scan and firmware-property parsing for Intel SoundWire controller discovery and enabled-link mask computation.
- Important symbols: module params `sdw_link_mask` and `sdw_ctrl_addr`; `is_link_enabled()`, `sdw_intel_scan_controller()`, namespace callback `sdw_intel_acpi_cb()`, exported `sdw_intel_acpi_scan()`.
- Dependencies/config: Uses ACPI handle walking under the parent `HDAS` scope, Intel-specific `_ADR` filtering (`SDW_LINK_TYPE` in bits 31..28), and firmware properties like `mipi-sdw-manager-list`, `mipi-sdw-master-count`, `intel-quirk-mask`.
- Integration role: Produces `struct sdw_intel_acpi_info` consumed later by SoundWire controller probe/startup to know which links firmware exposes and permits.
- Risks: Discovery is firmware-shape dependent; missing properties or unexpected namespace placement returns failure. The module params can mask out links or override the expected controller `_ADR`, which is useful for bring-up but also easy to misconfigure.
- Study notes: The code separates “controller exists” from “link enabled”; final `link_mask` is the intersection of firmware list, per-link firmware subproperties, and optional module override.

## `sources/bpf-next/sound/hda/core/local.h`
- Purpose: Private header for HD-audio core-local helpers not exposed as public API.
- Important symbols: sysfs lifecycle hooks `hda_widget_sysfs_*`, bus/device helpers `snd_hdac_bus_add_device()`, `snd_hdac_bus_remove_device()`, `snd_hdac_bus_queue_event()`, verb helpers `snd_hdac_bus_exec_verb()` and `snd_hdac_exec_verb()`, exported `hdac_dev_attr_groups`.
- Dependencies/config: Requires internal `struct hdac_bus`/`struct hdac_device` definitions from surrounding HDA core headers.
- Integration role: Glue header shared across core implementation files such as `regmap.c` and `sysfs.c`.
- Risks: None in-header; but these are internal interfaces, so callers rely on local invariants not documented here.
- Study notes: Useful map of cross-file dependencies inside `sound/hda/core`.

## `sources/bpf-next/sound/hda/core/regmap.c`
- Purpose: Regmap backend that maps “pseudo-registers” onto HD-audio verbs, with caching, PM-aware raw helpers, vendor-verb extensibility, and special handling for stereo amp/coefficient accesses.
- Important symbols: reg classification callbacks `hda_volatile_reg()`, `hda_writeable_reg()`, `hda_readable_reg()`; pseudo-access helpers for stereo amps and coefficients; core callbacks `hda_reg_read()`/`hda_reg_write()`; exported lifecycle/raw APIs `snd_hdac_regmap_init()`, `*_read_raw()`, `*_write_raw()`, `*_update_raw()`, `*_sync()`.
- Dependencies/config: Built on Linux regmap, HD-audio verb constants, PM helpers `snd_hdac_keep_power_up()`/`snd_hdac_power_down_pm()`, and local `snd_hdac_exec_verb()`. Uses `REGCACHE_MAPLE`.
- Integration role: Gives codec drivers a cached register-style interface over verb transactions, including uncached reads and “initialize once” semantics for legacy setup paths.
- Risks: Verb symmetry assumptions are explicit limitations; only a subset of verbs works cleanly. `caps_overwriting` short-circuits writes/readability broadly. Power-state failures return `-EAGAIN` or silently accept writes when `lazy_cache` is enabled, so callers must understand deferred sync behavior.
- Study notes: The pseudo-register encoding matters: the code derives the verb from bits 8..19, strips GET bits for writes, and emulates compound operations like stereo gain as multiple verbs.

## `sources/bpf-next/sound/hda/core/stream.c`
- Purpose: Core HD-audio stream state machine and DMA programming: assign/release streams, program BDLs, setup/reset/start/stop streams, synchronize multi-stream triggers, and manage optional SPIB/DRSM/DSP-loader paths.
- Important symbols: `snd_hdac_stream_init()`, `snd_hdac_stream_setup()`, `snd_hdac_stream_reset()`, `snd_hdac_stream_start()/stop()`, `snd_hdac_stream_assign()/release()`, BDL builders `setup_bdle()` and `snd_hdac_stream_setup_periods()`, sync helpers `snd_hdac_stream_timecounter_init()`, `snd_hdac_stream_sync_trigger()`, `snd_hdac_stream_sync()`, optional DSP helpers under `CONFIG_SND_HDA_DSP_LOADER`.
- Dependencies/config: Uses HDA stream registers (`SD_*`, `INTCTL`, `WALLCLK`), DMA buffers/sgbuf, PCM/compress runtimes, tracepoints, optional SPB/DRSM caps, and modern kernel guard macros.
- Integration role: This is the core transport layer under PCM/compress HDA drivers; callers fill format/buffer fields, then this file turns them into controller register programming and lifecycle transitions.
- Risks: BDL setup is sensitive to fragment sizing and `AZX_MAX_BDL_ENTRIES`; too many SG splits or 4K alignment constraints fail setup. Sync loops are polling-based and may force reset on stop timeout. Assignment uses a heuristic key and optional reverse ordering for codec quirks.
- Study notes: The comments define an implicit state model (`unused -> opened -> prepared -> running`). `snd_hdac_stream_setup()` also calculates period timing metadata (`period_wallclk`, negative-delay threshold) used elsewhere.

## `sources/bpf-next/sound/hda/core/sysfs.c`
- Purpose: Sysfs exposure for HD-audio codec identity and per-widget capability tree under a `widgets/` directory.
- Important symbols: codec attributes via `CODEC_ATTR*` macros, `hdac_dev_attr_groups`, widget attribute dispatch (`widget_attr_show/store`), widget data readers like `caps_show()`, `pin_cfg_show()`, `connections_show()`, and tree lifecycle `hda_widget_sysfs_init()/exit()/reinit()`.
- Dependencies/config: Uses kobject/sysfs APIs and HDA query helpers like `snd_hdac_get_wcaps()`, `snd_hdac_read_parm()`, `snd_hdac_get_connections()`, `snd_hdac_read()`.
- Integration role: Lets userspace inspect codec topology and capabilities in sysfs, including dynamic reinitialization when node ranges change.
- Risks: Tree creation/reinit has multiple allocation points; cleanup paths rely on `widget_tree_free()`. `hda_widget_sysfs_reinit()` reuses existing node kobjects selectively, so callers must hold `codec->widget_lock` as documented.
- Study notes: Widget directories are named by hex NID, and different attribute groups are used for generic nodes vs the AFG node.

## `sources/bpf-next/sound/hda/core/trace.c`
- Purpose: Instantiates HD-audio tracepoints by defining `CREATE_TRACE_POINTS` and including `trace.h`.
- Important symbols: none beyond the tracepoint generation pattern.
- Dependencies/config: Paired directly with `trace.h`.
- Integration role: Build-time companion translation unit required for `TRACE_EVENT` definitions.
- Risks: None visible.
- Study notes: All interesting trace semantics live in `trace.h`.

## `sources/bpf-next/sound/hda/core/trace.h`
- Purpose: Tracepoint definitions for HDA command/response flow, unsolicited events, and stream start/stop.
- Important symbols: `TRACE_EVENT(hda_send_cmd)`, `TRACE_EVENT(hda_get_response)`, `TRACE_EVENT(hda_unsol_event)`, `DECLARE_EVENT_CLASS(hdac_stream)`, `DEFINE_EVENT(... snd_hdac_stream_start/stop ...)`.
- Dependencies/config: Uses Linux tracepoint macros, `dev_name()`, and `struct hdac_bus`/`struct hdac_stream`.
- Integration role: Instrumentation surface consumed by `stream.c` and other core code for tracing controller behavior.
- Risks: Minimal; printed fields are compact and depend on command layout conventions.
- Study notes: `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` are set for local header generation, which is the standard kernel tracepoint pattern.

## `sources/bpf-next/sound/i2c/Makefile`
- Purpose: Build rules for ALSA’s generic sound-I2C support and a few top-level I2C-controlled chips.
- Important symbols/config: `snd-i2c-y := i2c.o`, per-chip objects `snd-cs8427-y`, `snd-tea6330t-y`; conditional module linkage via `CONFIG_SND_INTERWAVE_STB`, `CONFIG_SND_ICE1712`, `CONFIG_SND_ICE1724`; always descends into `other/` when `CONFIG_SND`.
- Integration role: Declares which helper/device objects are built and which higher-level drivers pull them in.
- Risks: Dependency wiring is manual; missing `obj-$(CONFIG_...)` links would silently omit support.
- Study notes: `snd-i2c.o` is the generic bus layer reused by several chip drivers in this group.

## `sources/bpf-next/sound/i2c/cs8427.c`
- Purpose: Driver-side control logic for the Cirrus Logic CS8427 IEC958 transceiver over ALSA’s internal I2C layer.
- Important symbols: `struct cs8427`, register accessors `snd_cs8427_reg_write()/reg_read()`, data-window helpers `snd_cs8427_select_corudata()` and `snd_cs8427_send_corudata()`, lifecycle `snd_cs8427_create()/init()/reset()`, IEC958 control builders and runtime update helpers `snd_cs8427_iec958_build()/active()/pcm()`.
- Dependencies/config: Uses ALSA I2C APIs, IEC958 status definitions, ALSA control interfaces, and chip-specific register constants from `sound/cs8427.h`.
- Integration role: Initializes the transceiver, keeps a local shadow `regmap`, exposes capture/playback IEC958 controls, and updates channel-status/user-data buffers based on PCM activity and sample rate.
- Risks: Hardware access is mostly write-then-trust; errors are reported but partial state updates can remain in cached fields. Reset logic depends on polling receiver unlock status until `reset_timeout`.
- Study notes: The chip uses indirect CS/U-data windows; the code flips `BSEL` and bit-reverses payload bytes before bulk writes. Playback “default” vs “PCM stream” status handling is stateful and tied to whether a playback substream is active.

## `sources/bpf-next/sound/i2c/i2c.c`
- Purpose: Generic ALSA-internal I2C abstraction plus a bit-banged default backend.
- Important symbols: object lifecycle `snd_i2c_bus_create()`, `snd_i2c_device_create()/free()`, generic ops `snd_i2c_sendbytes()/readbytes()/probeaddr()`, and bit-bang implementation `snd_i2c_bit_*`.
- Dependencies/config: Uses ALSA card/device infrastructure and `struct snd_i2c_ops`; default ops require low-level bus callbacks in `bus->hw_ops.bit`.
- Integration role: Provides the small bus/device framework used by legacy ALSA drivers that talk to codecs and mixers outside the kernel’s main I2C subsystem.
- Risks: Only 7-bit addressing is implemented; 10-bit returns `-EIO`. The bit-bang layer assumes synchronous GPIO-like operations and does not model retries or bus arbitration.
- Study notes: Bus objects can be nested (`master`/slave buses), but device transfer entry points always dispatch through the active bus ops.

## `sources/bpf-next/sound/i2c/other/Makefile`
- Purpose: Build rules for additional ALSA I2C/serial-controlled audio support chips.
- Important symbols/config: objects `snd-ak4114`, `snd-ak4117`, `snd-ak4113`, `snd-ak4xxx-adda`, `snd-pt2258`; conditional linkage to `CONFIG_SND_PDAUDIOCF`, `CONFIG_SND_ICE1712`, `CONFIG_SND_ICE1724`.
- Integration role: Groups codec/helper implementations used by specific PCI sound-card drivers.
- Risks: Same manual dependency wiring considerations as the parent Makefile.
- Study notes: These are chip-support libraries, not standalone card drivers.

## `sources/bpf-next/sound/i2c/other/ak4113.c`
- Purpose: Control/support library for the AK4113 S/PDIF receiver.
- Important symbols: `snd_ak4113_create()`, cached writes `snd_ak4113_reg_write()`, reset/init path `ak4113_init_regs()` and `snd_ak4113_reinit()`, status/rate polling `snd_ak4113_check_rate_and_errors()`, periodic worker `ak4113_stats()`, control/proc builders.
- Dependencies/config: Uses chip-specific callbacks `read`/`write`, delayed work, ALSA controls, procfs helpers, and PCM runtime interaction for stopping mismatched streams.
- Integration role: Tracks receiver status bits, counts/parses errors, exports IEC958 capture controls, and asynchronously notifies control changes while optionally stopping capture when external rate changes.
- Risks: The worker and reinit paths coordinate via `wq_processing` atomic and `reinit_mutex`; misuse by callers could race with teardown if lifecycle is wrong. Status/error counters are edge-detected from cached `rcs*` snapshots.
- Study notes: The code supports selectable input sources and exposes raw receiver channel status, preamble, and Q-subcode in addition to summarized error counters.

## `sources/bpf-next/sound/i2c/other/ak4114.c`
- Purpose: Control/support library for the AK4114 IEC958 receiver, including optional playback transmit-channel-status programming.
- Important symbols: `snd_ak4114_create()`, `snd_ak4114_reg_write()`, `snd_ak4114_reinit()`, `snd_ak4114_build()`, `snd_ak4114_check_rate_and_errors()`, helper `ak4114_notify()`.
- Dependencies/config: Similar to AK4113 but with separate cached arrays for writable regs and TX channel-status bytes (`txcsb`), plus delayed work and ALSA controls.
- Integration role: Monitors receiver state, exposes capture and optional playback IEC958 controls, and propagates hardware status changes via `snd_ctl_notify()`.
- Risks: Control-builder logic conditionally omits playback controls when no playback substream exists, so callers must tolerate sparse `kctls[]`. Error/change detection mixes bits from `RCS0` and `RCS1`; understanding chip docs is important when extending it.
- Study notes: Playback default IEC958 control writes directly to cached `txcsb` registers rather than deriving status from PCM runtime as CS8427 does.

## `sources/bpf-next/sound/i2c/other/ak4117.c`
- Purpose: Control/support library for the AK4117 IEC958 receiver using timer-based periodic polling instead of workqueues.
- Important symbols: `snd_ak4117_create()`, `snd_ak4117_reg_write()`, `snd_ak4117_reinit()`, `snd_ak4117_build()`, `snd_ak4117_check_rate_and_errors()`, timer callback `snd_ak4117_timer()`.
- Dependencies/config: Uses client-provided `read`/`write` callbacks, ALSA controls, and a kernel timer for polling.
- Integration role: Exposes rate/status/Q-subcode controls and continuously monitors external-rate/error changes to notify controls or stop active capture streams.
- Risks: Polling is timer-driven with no worker serialization beyond `chip->init`; extensions must respect that the timer re-arms itself every tick. Unlike AK4113/4114, exported symbols are plain `EXPORT_SYMBOL`, not GPL-only.
- Study notes: Very similar logical shape to AK4113, but lifecycle and concurrency are simpler because there is no delayed work queue.

## `sources/bpf-next/sound/i2c/other/ak4xxx-adda.c`
- Purpose: Shared support for several AKM ADC/DAC chips (AK4524/4528/4529/4355/4358/4381/4620/5365), covering reset/init sequences, cached register writes, mixer controls, TLV mappings, and proc dumps.
- Important symbols: `snd_akm4xxx_write()`, `snd_akm4xxx_reset()`, `snd_akm4xxx_init()`, control builders `snd_akm4xxx_build_controls()`, many per-control helpers plus encoding macros `AK_COMPOSE`, `AK_GET_*`.
- Dependencies/config: Uses caller-provided `ops.lock/write/unlock`, chip type enums from `sound/ak4xxx-adda.h`, ALSA control/TLV APIs, and procfs.
- Integration role: Abstracts chip-family differences so card drivers describe topology (`num_dacs`, `num_adcs`, per-channel info) and get standard mixer controls and reset behavior.
- Risks: Behavior is heavily type-switch/table driven; wrong `ak->type` or channel counts will misprogram register sequences. Volume semantics vary by chip, including nonlinear conversion, inverse scales, MSB-update quirks, and IPGA adjustment.
- Study notes: This file is best read as a mini framework: first chip-type init/reset tables, then generic control machinery parameterized by packed `private_value` metadata.

## `sources/bpf-next/sound/i2c/other/pt2258.c`
- Purpose: Support for the PT2258 6-channel analog volume controller over the ALSA I2C layer.
- Important symbols: `snd_pt2258_reset()`, stereo volume callbacks, mute-switch callbacks, `snd_pt2258_build_controls()`, `pt2258_channel_code[]`.
- Dependencies/config: Uses ALSA I2C APIs, cached software state (`volume[6]`, `mute`), and simple TLV dB scale.
- Integration role: Lets card drivers expose three stereo loopback volume controls plus a global loopback mute, translating logical 0..79 steps into PT2258 command bytes.
- Risks: Chip does not support reads; driver state is write-only shadow state, so desynchronization after bus errors or external reset is possible until `snd_pt2258_reset()` is run.
- Study notes: Volume is inverted in userspace presentation (`79 - hw_value`) so higher user value means louder output.

## `sources/bpf-next/sound/i2c/tea6330t.c`
- Purpose: Mixer/control support for the Philips TEA6330T tone/volume/fader chip over ALSA’s I2C layer.
- Important symbols: device-private `struct tea6330t`, detection `snd_tea6330t_detect()`, control callbacks for master switch/volume/bass/treble, lifecycle `snd_tea6330t_update_mixer()` and `snd_tea6330t_restore_mixer()`.
- Dependencies/config: Uses ALSA I2C and control APIs, card component registration, and chip register/address constants defined locally.
- Integration role: Creates the I2C device, initializes chip registers according to `equalizer`/`fader` mode, appends mixer-name/component strings, and adds user controls to the owning card.
- Risks: Driver stores effective register image in RAM and restores by searching bus devices by fixed address; if multiple matching devices existed on a bus, restore logic would pick the first one only. Fader support is initialized in state but not exposed as a control in this file.
- Study notes: Equalizer mode changes valid bass/treble ranges and default register offsets; treble control is omitted entirely when `equalizer` mode makes it unsupported.

## `sources/bpf-next/sound/isa/Kconfig`
- Purpose: Kconfig menu for ALSA ISA sound support and its subdrivers/libraries.
- Important symbols/config: top-level `menuconfig SND_ISA`, helper symbols like `SND_WSS_LIB`, `SND_SB8_DSP`, `SND_SB16_DSP`, and many card-specific tristates with `select`, `depends on`, module-name help text, and some firmware notes.
- Dependencies/config: Encodes build-time dependency graph for legacy ISA drivers, PnP/ISAPNP requirements, DMA/IOPORT prerequisites, and optional sequencer/CSP support.
- Integration role: Governs which ISA drivers and helper libraries are compiled and what subordinate modules they pull in.
- Risks: `select` chains are broad and can hide large transitive enablement. Some help text documents firmware/runtime expectations that are not enforced in Kconfig itself.
- Study notes: The file separates reusable helper configs from user-visible card options; `SND_ISA` itself defaults `y` when the platform supports ISA-like prerequisites.

## `sources/bpf-next/sound/isa/Makefile`
- Purpose: Build map for top-level ALSA ISA driver objects and subdirectories.
- Important symbols/config: per-driver object lists such as `snd-adlib-y`, `snd-als100-y`, etc.; conditional `obj-$(CONFIG_...)` lines; recursive descent into grouped subdirs like `ad1816a/`, `cs423x/`, `gus/`, `sb/`.
- Integration role: Connects Kconfig selections to actual object builds and partitions ISA support across multiple subdirectories.
- Risks: None beyond standard manual build wiring.
- Study notes: Single-file drivers live here directly; more complex families are split into dedicated subdirectories.

## `sources/bpf-next/sound/isa/ad1816a/Makefile`
- Purpose: Build rule for the AD1816A ISA driver.
- Important symbols/config: `snd-ad1816a-y := ad1816a.o ad1816a_lib.o` and `obj-$(CONFIG_SND_AD1816A) += snd-ad1816a.o`.
- Integration role: Assembles the AD1816A module from front-end and library objects when the Kconfig symbol is enabled.
- Risks: None visible.
- Study notes: The split suggests a shared/internal helper layer (`ad1816a_lib.o`) beneath the card driver entry object.
