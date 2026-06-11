## `sources/bpf-next/sound/firewire/amdtp-stream.h`
Purpose: core AMDTP stream/domain ABI for FireWire audio drivers; defines packet descriptors, stream state, rate/SYT metadata, and domain-level synchronization/wait helpers.

Important symbols/configuration: `enum cip_flags` encodes device/protocol quirks, `enum cip_sfc` maps nominal rates, `struct amdtp_stream` carries FW isoch context, PCM state, backend callback, and per-direction TX/RX context unions, and `struct amdtp_domain` coordinates multi-stream start/PCM pointering. Dependencies/integration: used by protocol backends such as AM824/DOT plus BeBoB/DICE drivers; depends on ALSA PCM, FireWire iso contexts, and `packets-buffer.h`. Risks/study notes: many flags are hardware-quirk gates and semantically subtle (`DBC`, `SYT`, header absence, replay); correctness depends on matching direction-specific state and `amdtp_domain_wait_ready()` timing.

## `sources/bpf-next/sound/firewire/bebob/Makefile`
Purpose: Kbuild manifest for the BeBoB FireWire ALSA module.

Important symbols/configuration: `snd-bebob-y` enumerates compilation units; `obj-$(CONFIG_SND_BEBOB)` exposes the module under config control. Integration role: shows driver split across command/stream/PCM/MIDI/HWDEP/model-quirk files. Study note: useful index for locating feature ownership.

## `sources/bpf-next/sound/firewire/bebob/bebob.c`
Purpose: module entry/probe/remove logic for BridgeCo BeBoB devices, including card allocation, device naming, quirk detection, stream discovery/init, and ALSA device registration.

Important symbols/configuration: `name_device()`, `detect_quirks()`, `bebob_probe()`, large `bebob_id_table`, and `SND_BEBOB_DEV_ENTRY` macro. Dependencies/integration: ties together `snd_bebob_spec` model ops, firmware loading for some M-Audio/BridgeCo bootloaders, duplex stream init, proc/MIDI/PCM/HWDEP creation, and FireWire driver registration. Risks/study notes: probe path mixes bootloader handling, special-model discovery, and a bus-reset workaround for some M-Audio devices; the static ID table is the main support matrix and quirk dispatch point.

## `sources/bpf-next/sound/firewire/bebob/bebob.h`
Purpose: shared BeBoB driver interface and state definition.

Important symbols/configuration: `struct snd_bebob`, `snd_bebob_spec` with `clock/rate/meter` hooks, stream formation tables, quirk bits, inline register reads, AV/C/BridgeCo helper declarations, and model-specific spec externs. Dependencies/integration: bridges ALSA core, FireWire core, AMDTP AM824 streaming, CMP, FCP, iso resources, and per-model helpers. Risks/study notes: `snd_bebob` is the central ownership object; many later files rely on `spec` indirection and on `tx_stream_formations/rx_stream_formations` being discovered correctly.

## `sources/bpf-next/sound/firewire/bebob/bebob_command.c`
Purpose: implements AV/C audio selector and BridgeCo vendor-extension transactions used to introspect/control plugs and stream format info.

Important symbols/configuration: `avc_audio_{set,get}_selector()`, `avc_bridgeco_get_plug_*()`, and helper fillers for extension commands. Dependencies/integration: all paths send FCP AV/C transactions and interpret BeBoB/BridgeCo-specific payload layouts; stream discovery and clock-source detection depend on these helpers. Risks/study notes: response-length/status checks are hand-coded and repeated; `avc_bridgeco_get_plug_input()` copies only 5 bytes into a 7-byte output buffer, so callers must rely only on the populated subset visible here.

## `sources/bpf-next/sound/firewire/bebob/bebob_focusrite.c`
Purpose: Focusrite Saffire/Saffire Pro model hooks for clock, rate, and metering behavior.

Important symbols/configuration: Saffire register offsets, `rates[]` lookup, `saffirepro_both_clk_freq_{get,set}()`, `saffirepro_both_clk_src_get()`, `saffire_meter_get()`, and exported specs such as `saffirepro_26_spec`, `saffire_le_spec`, `saffire_spec`. Dependencies/integration: plugged into `snd_bebob_spec` from probe-time ID matching; uses direct FireWire reads/writes, not generic BeBoB AV/C rate control for all models. Risks/study notes: clock-source mapping depends on comparing `spec->clock->types` pointer identity; meter channel reorder logic for Saffire LE is ad hoc and easy to regress.

## `sources/bpf-next/sound/firewire/bebob/bebob_hwdep.c`
Purpose: exposes BeBoB hwdep userspace interface for device info and stream lock notifications.

Important symbols/configuration: `hwdep_read/poll/ioctl`, `hwdep_get_info()`, lock state machine (`dev_lock_count`, `dev_lock_changed`), and `snd_bebob_create_hwdep_device()`. Dependencies/integration: uses ALSA hwdep/firewire UAPI and BeBoB stream lock helpers; integrates with userspace tools wanting exclusive access. Risks/study notes: lock state uses negative value for userspace ownership and positive values for driver opens elsewhere; notification delivery is edge-triggered via `dev_lock_changed`.

## `sources/bpf-next/sound/firewire/bebob/bebob_maudio.c`
Purpose: M-Audio-specific firmware boot, special clock/digital-format controls, and meter/spec definitions.

Important symbols/configuration: `snd_bebob_maudio_load_firmware()`, `snd_bebob_maudio_special_discover()`, `avc_maudio_set_special_clk()`, `special_stream_formation_set()`, multiple ALSA controls, and meter specs for FW410/Audiophile/Solo/Ozonic/NRV10/special firmware. Dependencies/integration: invoked from probe for bootloader models and for `maudio_special_spec`; relies on AV/C plus direct register reads for metering. Risks/study notes: special firmware paths require streams stopped before clock changes, manually seed cached params because querying is unsafe, and dynamically rewrite stream formations based on digital I/O mode.

## `sources/bpf-next/sound/firewire/bebob/bebob_midi.c`
Purpose: ALSA rawmidi frontend for BeBoB MIDI-over-AM824.

Important symbols/configuration: `midi_open/close`, capture/playback triggers calling `amdtp_am824_midi_trigger()`, and `snd_bebob_create_midi_devices()`. Dependencies/integration: reuses duplex stream reservation/start logic, increments shared `substreams_counter`, and binds MIDI ports to `tx_stream`/`rx_stream`. Risks/study notes: MIDI lifetime is coupled to duplex stream lifetime; stream lock release on error paths is important to avoid wedging userspace.

## `sources/bpf-next/sound/firewire/bebob/bebob_pcm.c`
Purpose: ALSA PCM frontend for BeBoB duplex streams.

Important symbols/configuration: rate/channel HW rules from discovered formations, `pcm_open/hw_params/hw_free/prepare/trigger/pointer/ack`, and `snd_bebob_create_pcm_devices()`. Dependencies/integration: constrains ALSA runtime from BeBoB formation tables and AMDTP AM824 limits, then delegates reservation/start to `snd_bebob_stream_*`. Risks/study notes: rate becomes fixed when using external clock or when another substream already reserved the domain; `substreams_counter` transitions are delicate because MIDI and PCM share the same reservation model.

## `sources/bpf-next/sound/firewire/bebob/bebob_proc.c`
Purpose: procfs diagnostics for BeBoB cards.

Important symbols/configuration: `proc_read_hw_info()`, `proc_read_meters()`, `proc_read_formation()`, `proc_read_clock()`, and `snd_bebob_proc_init()`. Dependencies/integration: surfaces info from firmware info register, meter callbacks, formation tables, and clock/rate hooks. Risks/study notes: output is only as accurate as model-specific meter parsers and current cached formations; useful for reverse-engineering unsupported models.

## `sources/bpf-next/sound/firewire/bebob/bebob_stream.c`
Purpose: BeBoB stream discovery, clock-source detection, CMP/AMDTP setup, reservation, start/stop, lock notifications, and stream-format parsing.

Important symbols/configuration: `snd_bebob_rate_table`, `snd_bebob_stream_{get,set}_rate()`, `snd_bebob_stream_get_clock_src()`, `parse_stream_formation()`, `snd_bebob_stream_discover()`, `snd_bebob_stream_{reserve,start,stop,destroy}_duplex()`, and stream lock helpers. Dependencies/integration: heavy consumer of BridgeCo AV/C helpers, CMP, AMDTP AM824, and per-model `spec->rate/clock`. Risks/study notes: this file contains most behavioral policy, including bus-reset recovery assumptions, initial DBC quirk handling, channel-position mapping, and start ordering; unsupported stream format entries abort discovery early.

## `sources/bpf-next/sound/firewire/bebob/bebob_terratec.c`
Purpose: Terratec Phase 88 Rack clock-selection hook.

Important symbols/configuration: `phase88_rack_clk_src_get()` interprets selector blocks 8/9 and exports `phase88_rack_spec`. Dependencies/integration: simple `snd_bebob_spec` specialization layered on generic BeBoB rate control. Study note: clock source is inferred from two selector values, not a single direct register.

## `sources/bpf-next/sound/firewire/bebob/bebob_yamaha_terratec.c`
Purpose: Yamaha GO44/GO46 and Terratec Phase 24/X24 clock/rate hook definitions.

Important symbols/configuration: `clk_src_get()`, `clock_spec`, `rate_spec`, and `yamaha_terratec_spec`; comments document 192 kHz behavioral limitations. Dependencies/integration: used by device table entries in `bebob.c`. Risks/study notes: visible code is simple, but comments flag user-visible instability/noise at 192 kHz under extra async traffic.

## `sources/bpf-next/sound/firewire/cmp.c`
Purpose: generic IEC 61883-1 CMP helper for reserving resources and manipulating iPCR/oPCR state.

Important symbols/configuration: `cmp_connection_*()` API, `pcr_modify()` compare-swap loop, PCR/MPR bitfield helpers, `get_overhead_id()`, and bus-reset handling policy. Dependencies/integration: used by BeBoB stream code; depends on `fw_iso_resources` and `snd_fw_transaction()`. Risks/study notes: correctness relies on compare-swap against FireWire generation, online/in-use checks, and keeping `last_pcr_value` in sync; broken bus-reset handling here would destabilize all CMP users.

## `sources/bpf-next/sound/firewire/cmp.h`
Purpose: public header for CMP connection management.

Important symbols/configuration: `enum cmp_direction`, `struct cmp_connection`, and reserve/establish/break API. Dependencies/integration: shared contract for drivers that manage FireWire point-to-point streams. Study note: the structure stores both resource allocation state and last PCR state, so callers should treat it as stateful, not stateless helper context.

## `sources/bpf-next/sound/firewire/dice/Makefile`
Purpose: Kbuild manifest for the DICE FireWire ALSA module.

Important symbols/configuration: `snd-dice-y` lists core, model-detection, transaction, stream, PCM/MIDI/HWDEP, and extension units; `obj-$(CONFIG_SND_DICE)` enables the module. Study note: useful map of where device-family quirks live.

## `sources/bpf-next/sound/firewire/dice/dice-alesis.c`
Purpose: hardcoded stream-format detection for Alesis iO14/iO26 and MasterControl.

Important symbols/configuration: static PCM channel tables and `snd_dice_detect_alesis_formats()`/`snd_dice_detect_alesis_mastercontrol_formats()`. Dependencies/integration: populates `snd_dice` channel/midi caches during probe instead of querying extension/current-format paths. Risks/study notes: logic infers iO14 vs iO26 from `TX_NUMBER_AUDIO`; wrong firmware values would mis-size all ALSA exposure.

## `sources/bpf-next/sound/firewire/dice/dice-extension.c`
Purpose: parser for TCAT extension application space to obtain detailed per-rate stream formats.

Important symbols/configuration: extension-space offsets, `read_stream_entries()`, `detect_stream_formats()`, and `snd_dice_detect_extension_formats()`. Dependencies/integration: first-choice format detection path for extension-capable devices; fills `tx_pcm_chs/rx_pcm_chs` and MIDI caches. Risks/study notes: it intentionally rejects duplicated pointer offsets as malformed and falls back to limited functionality; base-offset math is protocol-specific and easy to misread.

## `sources/bpf-next/sound/firewire/dice/dice-focusrite.c`
Purpose: special format detection for a Focusrite Saffire Pro 40 variant lacking TCAT extension support.

Important symbols/configuration: `snd_dice_detect_focusrite_pro40_tcd3070_formats()` hardcodes low/mid-rate channel counts. Dependencies/integration: selected directly from `dice_id_table` for one model quirk. Study note: this is a narrow escape hatch for a nonstandard hardware revision.

## `sources/bpf-next/sound/firewire/dice/dice-harman.c`
Purpose: hardcoded format detection for Harman/Lexicon I-ONYX FW810S.

Important symbols/configuration: `snd_dice_detect_harman_formats()` fills the same stream shape for low/mid rates. Dependencies/integration: another probe-time fallback instead of dynamic detection. Study note: no high-rate support is advertised here.

## `sources/bpf-next/sound/firewire/dice/dice-hwdep.c`
Purpose: DICE hwdep userspace interface for device info, lock status, and DICE async notifications.

Important symbols/configuration: `hwdep_read()` multiplexes `SNDRV_FIREWIRE_EVENT_LOCK_STATUS` and `SNDRV_FIREWIRE_EVENT_DICE_NOTIFICATION`, plus `snd_dice_create_hwdep()`. Dependencies/integration: fed by `notification_bits` set from transaction-layer callback and by stream lock helpers. Risks/study notes: event coalescing is lossy by design because notification bits are ORed and then cleared on read.

## `sources/bpf-next/sound/firewire/dice/dice-interface.h`
Purpose: protocol/register definition header for the DICE private address space.

Important symbols/configuration: base address `DICE_PRIVATE_SPACE`, section offsets/sizes, global clock/notification/enable/status registers, TX/RX stream registers, and ext-sync definitions. Dependencies/integration: used across transaction/proc/stream code as the authoritative register ABI. Study note: comments are dense and valuable; this file is the primary hardware contract for DICE support.

## `sources/bpf-next/sound/firewire/dice/dice-midi.c`
Purpose: ALSA rawmidi frontend for DICE MIDI-over-AM824.

Important symbols/configuration: `midi_open/close`, trigger callbacks using first tx/rx stream only, MIDI port count aggregation across streams, and `snd_dice_create_midi()`. Dependencies/integration: shares duplex reservation/start with PCM, and assumes MIDI data lives on stream index 0 as noted in `dice.h`. Risks/study notes: max-per-stream port aggregation means ALSA exposes the maximum seen across modes/streams, not a per-mode dynamic count.

## `sources/bpf-next/sound/firewire/dice/dice-mytek.c`
Purpose: hardcoded format table for Mytek Stereo 192 DSD-DAC.

Important symbols/configuration: `struct dice_mytek_spec`, single `stereo_192_dsd_dac` table, and `snd_dice_detect_mytek_formats()`. Dependencies/integration: probe-time fallback with no MIDI support. Study note: comments explicitly say other Mytek DICE models are not covered.

## `sources/bpf-next/sound/firewire/dice/dice-pcm.c`
Purpose: ALSA PCM frontend for DICE devices.

Important symbols/configuration: rate/channel constraints by DICE rate mode, `pcm_open/hw_params/hw_free/prepare/trigger/pointer/ack`, and `snd_dice_create_pcm()`. Dependencies/integration: reads clock source/rate via transaction layer, uses `snd_dice_stream_get_rate_mode()`, AMDTP AM824 constraints, and duplex stream manager. Risks/study notes: high-rate “double PCM frame” quirk alters period/buffer math and is easy to mishandle; stream device index maps directly to DICE stream index.

## `sources/bpf-next/sound/firewire/dice/dice-presonus.c`
Purpose: hardcoded format detection for Presonus FireStudio.

Important symbols/configuration: `dice_presonus_spec`, CSR model scan, and `snd_dice_detect_presonus_formats()`. Dependencies/integration: chosen via ID table; sets MIDI presence on first stream only. Study note: exact match support is limited to one visible model ID.

## `sources/bpf-next/sound/firewire/dice/dice-proc.c`
Purpose: procfs diagnostics for DICE register space and cached stream formations.

Important symbols/configuration: `dice_proc_read_mem()`, `dice_proc_fixup_string()`, `dice_proc_read()`, `dice_proc_read_formation()`, and `snd_dice_create_proc()`. Dependencies/integration: decodes the ABI from `dice-interface.h` and cached `snd_dice` format arrays. Risks/study notes: strings require endian fixups because firmware swaps every quadlet; proc output is a good way to validate transaction parsing and current device state.

## `sources/bpf-next/sound/firewire/dice/dice-stream.c`
Purpose: DICE stream/rate-mode logic, resource reservation, device register programming, start/stop/update, and fallback current-format detection.

Important symbols/configuration: `snd_dice_rates`, `snd_dice_stream_get_rate_mode()`, `select_clock()`, `keep_resources()` with “dual wire” handling, `snd_dice_stream_{reserve,start,stop,init,destroy,update}_duplex()`, and `snd_dice_stream_detect_current_formats()`. Dependencies/integration: central orchestrator over transaction layer, FW iso resources, AMDTP AM824, ALSA period sizing, and model-populated channel caches. Risks/study notes: this is the main quirk-heavy file; high-rate channel doubling, clock-accept completion timing, bus-reset generation updates, and register-size re-reads after clock changes are all critical.

## `sources/bpf-next/sound/firewire/dice/dice-tcelectronic.c`
Purpose: hardcoded stream-format tables for several TC Electronic models.

Important symbols/configuration: per-model `dice_tc_spec` tables and `snd_dice_detect_tcelectronic_formats()` using CSR model lookup. Dependencies/integration: selected directly from `dice_id_table`. Study note: model support is entirely table-driven here, which makes adding variants straightforward if exact I/O layouts are known.

## `sources/bpf-next/sound/firewire/dice/dice-teac.c`
Purpose: TEAC/Tascam-specific format detection for IF-FW/DM MkII.

Important symbols/configuration: `snd_dice_detect_teac_formats()` infers whether second streams exist from `TX_NUMBER`/`RX_NUMBER` and hardcodes 16-channel low/mid layouts plus 1 MIDI port. Dependencies/integration: hooked by a special ID-table entry with nonstandard version/specifier values. Risks/study notes: no high-rate channels are exposed in visible code.

## `sources/bpf-next/sound/firewire/dice/dice-transaction.c`
Purpose: DICE low-level register I/O, owner/notification registration, rate/clock reads, global enable, and private-space discovery.

Important symbols/configuration: `snd_dice_transaction_{read,write}`, `snd_dice_transaction_get_{clock_source,rate}()`, notification callback, owner compare-swap registration, `get_subaddrs()`, and init/reinit/destroy routines. Dependencies/integration: foundational layer for all DICE control/stream code; uses FireWire transactions and address handlers directly against `dice-interface.h`. Risks/study notes: owner registration and notification callback sequencing are central for reliability; `get_subaddrs()` validates firmware layout/version before anything else can work.

## `sources/bpf-next/sound/firewire/dice/dice-weiss.c`
Purpose: hardcoded format detection for several Weiss DICE devices.

Important symbols/configuration: multiple `dice_weiss_spec` tables and `snd_dice_detect_weiss_formats()` with CSR model lookup. Dependencies/integration: probe-time cache fill only; no MIDI paths are enabled. Study note: most models are simple 2-channel layouts, with AFI1 as the notable 24/16/8-channel exception.

## `sources/bpf-next/sound/firewire/dice/dice.c`
Purpose: module entry/probe/remove/bus-reset logic for DICE devices, plus the model ID table.

Important symbols/configuration: `check_dice_category()`, `check_clock_caps()`, `dice_card_strings()`, `dice_probe()`, `dice_bus_reset()`, and `dice_id_table`. Dependencies/integration: ties together transaction init, model-specific format detection, duplex stream init, proc/PCM/MIDI/HWDEP creation, and FireWire driver registration. Risks/study notes: probe behavior depends heavily on whether `driver_data` supplies a detector; bus reset re-registers notifications then forces stream-side resynchronization rather than transparent recovery.

## `sources/bpf-next/sound/firewire/dice/dice.h`
Purpose: shared DICE driver state and API definitions.

Important symbols/configuration: `struct snd_dice`, `MAX_STREAMS`, `enum snd_dice_rate_mode`, transaction wrapper inlines, and declarations for stream/PCM/MIDI/HWDEP/model-detect helpers. Dependencies/integration: consolidates ALSA, FireWire, AM824, iso resources, notifications, and stream caches into one driver object. Study note: `snd_dice` carries both control-plane state and all stream/resource arrays, so most DICE files mutate shared fields here.

## `sources/bpf-next/sound/firewire/digi00x/Makefile`
Purpose: Kbuild manifest for Digidesign Digi00x driver.

Important symbols/configuration: `snd-firewire-digi00x-y` lists AMDTP DOT protocol, stream/control/PCM/MIDI/HWDEP units; `obj-$(CONFIG_SND_FIREWIRE_DIGI00X)` controls module build. Study note: shows this family uses a custom protocol backend (`amdtp-dot.c`) instead of plain AM824.

## `sources/bpf-next/sound/firewire/digi00x/amdtp-dot.c`
Purpose: AMDTP backend for Digi 002/003 “double-oh-three” audio/MIDI transport, including payload encode/decode and protocol parameterization.

Important symbols/configuration: `struct amdtp_dot`, scramble helpers `dot_scrt()`/`dot_encode_step()`, `amdtp_dot_set_parameters()`, PCM read/write helpers, MIDI rate limiting, `process_{ir,it}_ctx_payloads()`, and `amdtp_dot_init()/reset()`. Dependencies/integration: built on generic `amdtp_stream`; exposes custom format/CIP settings (`CIP_NONBLOCKING | CIP_UNAWARE_SYT`) and is triggered by Digi00x stream/MIDI/PCM code. Risks/study notes: the proprietary scramble algorithm and MIDI port encoding are the hard parts; incorrect state reset or port mapping would corrupt data silently.

## `sources/bpf-next/sound/firewire/digi00x/digi00x-hwdep.c`
Purpose: hwdep userspace interface for Digi00x info, lock status, and async device messages.

Important symbols/configuration: `hwdep_read()` multiplexes lock and `SNDRV_FIREWIRE_EVENT_DIGI00X_MESSAGE`, plus usual info/lock/unlock/release plumbing and `snd_dg00x_create_hwdep_device()`. Dependencies/integration: mirrors BeBoB/DICE patterns but adds family-specific async message delivery via `dg00x->msg`. Risks/study notes: userspace must drain both lock and message events from one queue.

## `sources/bpf-next/sound/firewire/digi00x/digi00x-midi.c`
Purpose: ALSA rawmidi frontend for Digi00x physical and console MIDI ports.

Important symbols/configuration: `midi_open/close`, trigger functions mapping ALSA devices/substreams to DOT ports, `add_substream_pair()`, and `snd_dg00x_create_midi_devices()`. Dependencies/integration: uses `amdtp_dot_midi_trigger()` on the custom DOT streams and shares duplex reservation/start with the rest of the driver. Risks/study notes: visible naming logic appears inverted in `add_substream_pair()` (`!is_console` uses `"%s control"`), worth verifying against intended device labeling.
