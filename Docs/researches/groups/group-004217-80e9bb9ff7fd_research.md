## `sources/bpf-next/sound/firewire/motu/motu-pcm.c`
- Purpose: ALSA PCM frontend for MOTU FireWire devices; maps ALSA open/prepare/trigger/pointer/ack lifecycle onto shared duplex AMDTP streams.
- Important symbols: `motu_rate_constraint()` and `motu_channels_constraint()` derive valid rate/channel pairs from `snd_motu_clock_rates[]` and `snd_motu_packet_format.pcm_chunks[]`; `init_hw_info()` selects tx/rx stream and installs ALSA hw rules; `pcm_hw_params()` reserves duplex resources and increments `substreams_counter`; `capture_prepare()`/`playback_prepare()` start duplex and bind PCM substream to `amdtp_stream_pcm_prepare()`.
- Dependencies: ALSA PCM hw-rule APIs, `amdtp_domain_*`, `amdtp_motu_add_pcm_hw_constraints()`, protocol helpers for current clock source/rate, and `snd_motu_stream_*` resource/session management.
- Integration role: Sits above `motu-stream.c`; enforces current-clock constraints when clock is externally sourced or a stream is already reserved, so multiple substreams share one hardware session safely.
- Risks: `capture_prepare()` returns `0` even if `snd_motu_stream_start_duplex()` fails, unlike playback path which returns `err`; channel/rate bitmasks rely on `pcm_chunks[mode]` being pre-cached correctly; substream counter correctness depends on ALSA state transitions.
- Study notes: Clock-source policy is central here: external/SPH clocks pin sample rate and may also pin period/buffer sizes to the already-running domain settings.

## `sources/bpf-next/sound/firewire/motu/motu-proc.c`
- Purpose: Exposes debug/procfs views under `/proc/asound/.../firewire/` for current clocking and packet format state.
- Important symbols: `clock_names[]` maps `enum snd_motu_clock_source`; `proc_read_clock()` prints current rate/source; `proc_read_format()` dumps tx/rx message chunks, fixed chunks from `motu->spec`, and computed total PCM chunks per nominal clock rate.
- Dependencies: ALSA info entry helpers, protocol clock getters, and packet-format caching via `snd_motu_protocol_cache_packet_formats()`.
- Integration role: Read-only diagnostics for developers/userspace tooling to inspect model-dependent runtime format derivation.
- Risks: No locking around reads; values can race with streaming reconfiguration. `clock_names[source]` assumes protocol code never returns an out-of-range enum.
- Study notes: The format dump makes the fixed-vs-detected chunk split explicit, which is useful for understanding optical/SPDIF-dependent channel count changes.

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v1.c`
- Purpose: Model-specific register protocol for first-generation MOTU devices (`828`, `896`): clock rate/source control, fetch-mode switching, and packet-format detection.
- Important symbols: Register maps at `0x0b00`/`0x0b14`; `snd_motu_protocol_v1_get/set_clock_rate()`, `...get_clock_source()`, `...switch_fetching_mode()`, `...cache_packet_formats()`. Specs `snd_motu_spec_828`/`_896` define fixed PCM chunks and protocol version.
- Dependencies: Raw register I/O via `snd_motu_transaction_read/write()`, endian conversion, and `snd_motu_spec` identity checks.
- Integration role: Backend used through `motu.h` inline dispatchers so higher layers stay protocol-agnostic.
- Risks: Hard-coded bit interpretations are device-specific and brittle; `switch_fetching_mode_828()` sleeps 100 ms as a timing workaround; unsupported models return `-ENXIO`, so spec selection must be exact.
- Study notes: Packet format caching starts from fixed chunk tables, then adds optical channels when interface mode indicates ADAT instead of SPDIF.

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v2.c`
- Purpose: Protocol v2 support for `828mk2`, `896HD`, `Traveler`, `UltraLite`, `8pre`; handles indexed clock fields, optical interface config, model-specific fetch-mode quirks, and runtime packet-format derivation.
- Important symbols: `V2_CLOCK_STATUS_OFFSET`, `V2_IN_OUT_CONF_OFFSET`; `get_clock_rate()`, `get_clock_source()`, `switch_fetching_mode_cyclone()/spartan()`, `snd_motu_protocol_v2_cache_packet_formats()`. Spec tables carry MIDI-quadlet and DSP flags.
- Dependencies: Same transaction layer as v1 plus `snd_motu_clock_rates[]` indexing and spec flag checks.
- Integration role: Supplies v2-specific behavior hidden behind common protocol inline wrappers; also declares per-model ABI-relevant fixed chunk baselines and capability flags.
- Risks: In `get_clock_source()`, the SPDIF optical/coax decision appears to inspect `data` instead of the newly read optical-config register, which is suspicious; fetch-mode semantics differ by FPGA family and external-clock/rate combination.
- Study notes: `8pre` is special: two optical interfaces and asymmetric fixed rx/tx chunk counts; chunk growth at higher rates can be 4 or 8 depending on interface count.

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v3.c`
- Purpose: Protocol v3 support for later MOTU models, including asynchronous wait for clock-change completion and optical-interface-A/B aware source/format decoding.
- Important symbols: `V3_CLOCK_STATUS_OFFSET`, `V3_OPT_IFACE_MODE_OFFSET`, `V3_MSG_FLAG_CLK_CHANGED`, `V3_CLK_WAIT_MSEC`; `snd_motu_protocol_v3_set_clock_rate()` clears fetch mode, writes rate index, then waits on `motu->hwdep_wait` for async message; `detect_packet_formats_with_opt_ifaces()` expands chunks per enabled optical port/mode.
- Dependencies: Transaction layer, wait queues, async message state `motu->msg`, and spec identity checks for which devices have configurable optical interfaces.
- Integration role: Connects register writes with asynchronous completion notifications from `motu-transaction.c`; spec declarations encode MIDI-quadlet placement and DSP command/register parser choice.
- Risks: Clock-rate changes can block up to 4 s and fail with `-ETIMEDOUT`; `switch_fetching_mode()` returns `0` instead of propagating read failure when initial register read fails; format logic is gated by explicit spec pointer comparisons.
- Study notes: Hybrid vs FireWire-only 828mk3 differ in `rx_fixed_pcm_chunks`, documenting transport-visible dummy chunks at higher rates.

## `sources/bpf-next/sound/firewire/motu/motu-register-dsp-message-parser.c`
- Purpose: Parses embedded DSP/status messages carried inside isochronous tx packets for register-DSP MOTU devices, maintaining cached meter/parameter state and a small event queue for hwdep consumers.
- Important symbols: `enum register_dsp_msg_type`; `struct msg_parser` with cached `meter`, `param`, and `event_queue`; `snd_motu_register_dsp_message_parser_parse()` walks packet data blocks, decodes message bytes, updates caches, and emits packed 32-bit events via `queue_event()`.
- Dependencies: Packet descriptors from AMDTP receive path, MOTU spec checks for 4pre/AudioExpress byte-layout quirk, FireWire hwdep wait queue, and ALSA UAPI DSP structs.
- Integration role: Streaming-side parser feeding hwdep-visible control/meter snapshots without a separate polling transaction path.
- Risks: Event queue has no overrun check by design; `snd_motu_register_dsp_message_parser_count_event()` reads queue indices without locking; parser state machines (`prev_mixer_src_type`, `prev_msg_type`) assume stable message ordering and may misattribute values if the device reorders messages.
- Study notes: Meter messages intentionally do not update `prev_msg_type` semantics; they can interleave with parameter messages and are treated as non-cacheable sequencing markers.

## `sources/bpf-next/sound/firewire/motu/motu-stream.c`
- Purpose: Owns duplex stream/resource/session lifecycle for MOTU devices: parameter setup, FireWire isochronous channel allocation, session register programming, AMDTP domain start/stop, and device lock notifications.
- Important symbols: `keep_resources()` configures AMDTP with `snd_motu_packet_format` and optional MIDI ports; `begin_session()`/`finish_session()` program `ISOC_COMM_CONTROL`; `snd_motu_stream_reserve_duplex()` handles rate changes, frees/reallocates resources, updates packet formats, sizes the replay cache; `snd_motu_stream_start_duplex()` ensures packet format registers, initializes DSP parser, starts domain, waits ready, then enables fetch mode.
- Dependencies: `fw_iso_resources`, `amdtp_domain`, `amdtp_motu_init/set_parameters`, protocol helpers, device spec flags, and the cache structure used by AMDTP replay logic.
- Integration role: Central shared backend used by PCM and MIDI/hwdep layers; it serializes hardware reconfiguration and abstracts protocol-version specifics.
- Risks: Reserve/start logic is stateful and pointer-identity/spec-flag driven; replay cache allocation uses `tx_stream.syt_interval * frames_per_buffer`, so bad stream params propagate into memory sizing; session teardown ignores some write failures.
- Study notes: `ensure_packet_formats()` toggles “exclude differed data chunks” flags when runtime format matches fixed chunks, hinting that hardware has a compact packet mode.

## `sources/bpf-next/sound/firewire/motu/motu-transaction.c`
- Purpose: Thin raw register transaction layer plus registration of a FireWire async message address for device-to-host notifications.
- Important symbols: `snd_motu_transaction_read/write()` choose quadlet vs block tcode based on size; `handle_message()` accepts only quadlet writes to the registered offset and stores `motu->msg`; `snd_motu_transaction_register/reregister/unregister()` manage FireWire address handler and program device async address registers.
- Dependencies: FireWire core request/response APIs and `snd_fw_transaction()`.
- Integration role: Foundation for all MOTU protocol register access and for v3 clock-change notification delivery into `motu->hwdep_wait`.
- Risks: Only 4-byte async messages are accepted; unregister writes zeros without checking errors; higher layers depend on `motu->msg` meaning different things over time.
- Study notes: The registered address is in high memory (`0xffffe0000000..ffff`), and bus-reset handling must reprogram the device-side target registers.

## `sources/bpf-next/sound/firewire/motu/motu.c`
- Purpose: Top-level FireWire driver module: model matching, card naming, probe/remove/update, and subdevice creation order.
- Important symbols: `snd_motu_clock_rates[]` encodes mode-to-rate mapping used throughout protocol/PCM code; `motu_probe()` allocates `snd_card`, sets `motu->spec` from `driver_data`, registers async transactions, initializes streams, procfs, PCM, MIDI, hwdep, DSP parser, then registers card; `motu_id_table[]` maps config-ROM versions to per-model specs.
- Dependencies: ALSA card core, FireWire bus driver API, all MOTU submodules, and spec objects declared in protocol files.
- Integration role: Composition root for the driver; spec pointer identity is the primary dynamic-dispatch mechanism.
- Risks: Probe flow assumes all required subcomponents are available in the selected build; spec misassociation would corrupt protocol behavior broadly.
- Study notes: Bus `update` only re-registers the async address, while stream update/reset recovery lives elsewhere.

## `sources/bpf-next/sound/firewire/motu/motu.h`
- Purpose: Shared interface and data model for MOTU driver modules.
- Important symbols: `struct snd_motu_packet_format`, `struct amdtp_motu_cache`, `struct snd_motu`, `enum snd_motu_spec_flags`, `enum snd_motu_clock_source`, `enum snd_motu_protocol_version`, `struct snd_motu_spec`; inline protocol dispatchers select v1/v2/v3 implementation by `spec->protocol_version`.
- Dependencies: ALSA core types, FireWire types, internal `lib.h`, `amdtp-stream.h`, `iso-resources.h`.
- Integration role: ABI between MOTU compilation units; spec flags determine MIDI slot layout and DSP parser class.
- Risks: Extensive reliance on spec pointer equality in .c files means spec objects are effectively part of runtime ABI; `message_parser` is typeless `void *`, so parser selection must stay consistent with spec flags.
- Study notes: Packet formats carry byte offsets for MIDI and PCM plus per-rate-mode chunk counts; that structure is the bridge between protocol discovery and AMDTP packetization.

## `sources/bpf-next/sound/firewire/oxfw/Makefile`
- Purpose: Kbuild manifest for the OXFW FireWire driver module.
- Important symbols/configuration: Builds composite object `snd-oxfw.o` from command/stream/pcm/proc/midi/hwdep/spkr/scs1x/core sources; exported when `CONFIG_SND_OXFW` is enabled.
- Dependencies: Kbuild `obj-$(CONFIG_...)` pattern.
- Integration role: Defines which translation units participate in the OXFW module and therefore its feature surface.
- Risks: Ordering is mostly irrelevant here, but missing an object would silently drop related runtime functionality.
- Study notes: `oxfw-spkr.o` and `oxfw-scs1x.o` are built unconditionally into the module even though they activate only for certain vendor quirks.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-command.c`
- Purpose: Encodes AV/C commands for stream format set/get and general signal-format inquiry on OXFW devices.
- Important symbols: `avc_stream_set_format()`, `avc_stream_get_format()`, `avc_general_inquiry_sig_fmt()`; command buffers are manually assembled and validated against echoed fields in `fcp_avc_transaction()`.
- Dependencies: FireWire AV/C transport helper `fcp_avc_transaction()`, AM824/CIP rate tables from included headers.
- Integration role: Control-plane backend for `oxfw-stream.c` discovery and reconfiguration.
- Risks: Manual buffer construction is brittle; error mapping treats short responses and unexpected status bytes as transport/config errors; callers must size response buffers correctly.
- Study notes: `get_format()` normalizes replies by stripping protocol header bytes so callers see only stream-format payloads.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-hwdep.c`
- Purpose: Implements hwdep interface for OXFW lock-state notifications and FireWire device info.
- Important symbols: `hwdep_read()` blocks until `dev_lock_changed`; `hwdep_poll()` mirrors that wait queue; ioctl handlers expose `SNDRV_FIREWIRE_IOCTL_GET_INFO/LOCK/UNLOCK`; `snd_oxfw_create_hwdep()` registers an exclusive hwdep node.
- Dependencies: ALSA hwdep API, shared lock counters in `struct snd_oxfw`, and FireWire GUID/device metadata.
- Integration role: Userspace coordination channel so external tools can lock out ALSA stream users and observe lock transitions.
- Risks: No event queue beyond lock status, so only edge-triggered state changes are exposed; lock semantics rely on negative `dev_lock_count` for userspace ownership.
- Study notes: This hwdep path matches the pattern used in the MOTU and TASCAM drivers.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-midi.c`
- Purpose: ALSA rawmidi frontend for OXFW devices using AMDTP AM824 MIDI multiplexing inside the shared duplex streams.
- Important symbols: open handlers reserve/start duplex streams and bump `substreams_count`; trigger handlers call `amdtp_am824_midi_trigger()` on tx/rx streams; `snd_oxfw_create_midi()` sizes ports from discovered formation data and names substreams.
- Dependencies: `snd_oxfw_stream_*`, rawmidi APIs, and AM824 MIDI trigger helpers.
- Integration role: Shares the same transport/session as PCM, so MIDI open can start the duplex stream even without active PCM.
- Risks: Playback open increments `substreams_count` but does not decrement it if `snd_oxfw_stream_start_duplex()` fails after successful reserve; lock release paths depend on open failure handling being exact.
- Study notes: Unlike PCM, MIDI reserves a stream direction explicitly (`tx_stream` for capture, `rx_stream` for playback) because format changes are direction-sensitive.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-pcm.c`
- Purpose: ALSA PCM frontend for OXFW devices; derives valid hw params from discovered AV/C stream-format entries.
- Important symbols: `hw_rule_rate()` and `hw_rule_channels()` parse each cached format via `snd_oxfw_stream_parse_format()`; `limit_channels_and_rates()` summarizes supported min/max/rate-bitmask; `limit_to_current_params()` pins capture/playback to current device formation when a shared stream is already reserved.
- Dependencies: Discovered format arrays in `struct snd_oxfw`, `snd_oxfw_stream_get_current_formation()`, `snd_oxfw_stream_reserve/start/stop_duplex()`, and AM824 PCM constraint helper.
- Integration role: Maps AV/C format descriptors into ALSA hw constraints and binds PCM lifecycle to OXFW stream management.
- Risks: `hw_rule_channels()` has unusual duplicate-filter logic and uses `list[count]` before full duplicate scan; correctness depends on format arrays being NULL-terminated and parseable.
- Study notes: Capture and playback `hw_params` are split because stream-format changes are applied per direction on OXFW hardware.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-proc.c`
- Purpose: Procfs diagnostics for currently active and available OXFW stream formations.
- Important symbols: `proc_read_formation()` prints all cached input and output formats, marking the one equal to current formation with `*`; `snd_oxfw_proc_init()` creates `/proc/asound/.../firewire/formation`.
- Dependencies: Current-formation query and format parser from `oxfw-stream.c`, ALSA info helpers.
- Integration role: Debug surface for stream discovery/reconfiguration logic.
- Risks: No locking around format arrays or current-formation reads, so output can race device changes.
- Study notes: The proc output makes the discovered AV/C format list directly visible, which is useful when debugging `assumed` vs explicit LIST-based formats.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-scs1x.c`
- Purpose: Stanton SCS.1x quirk module providing a custom asynchronous FireWire transport for MIDI-like control messages, including address registration and packet encoding/decoding.
- Important symbols: `struct fw_scs1x`; `handle_hss()` receives quadlet/block writes at the registered high-memory address and feeds `midi_input_packet()`; `scs_output_work()` repackages rawmidi bytes into Stanton HSS1394 packets, handling running status, escaped SysEx framing, and async retransmission flow.
- Dependencies: FireWire address handlers/transactions, workqueues, rawmidi receive/transmit APIs, and vendor-specific wire protocol constants.
- Integration role: Alternative MIDI/control path activated by `SND_OXFW_QUIRK_SCS_TRANSACTION`, separate from standard AM824 MIDI.
- Risks: The encoder is complex and stateful; mistakes in escape/running-status handling can corrupt controller communication. Output flow uses shared mutable state without explicit locking, relying on workqueue serialization and callback ordering.
- Study notes: `register_address()` writes a vendor tag plus handler offset to `HSS1394_ADDRESS`, indicating the device’s destination for future async notifications.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-spkr.c`
- Purpose: Adds mixer controls for legacy “firewire-speakers” compatible devices via AV/C Feature function-block mute/volume commands.
- Important symbols: `struct fw_spkr`; `avc_audio_feature_mute()` and `...volume()` perform AV/C feature transactions; ALSA control callbacks `spkr_mute_get/put()` and `spkr_volume_get/put()` expose switch/volume controls.
- Dependencies: FCP AV/C transport, ALSA control API, and `oxfw->spec` being repurposed as a `struct fw_spkr *` for these devices.
- Integration role: Optional quirk path for Griffin FireWave and LaCie speakers, preserving old userspace control naming.
- Risks: `oxfw->spec` is used as a typeless side-channel for multiple unrelated quirk structs across the driver; volume channel remapping via `channel_map[]` is non-obvious and easy to break.
- Study notes: The code supports both per-channel writes and a master-style write when all requested volumes are equal.

## `sources/bpf-next/sound/firewire/oxfw/oxfw-stream.c`
- Purpose: Main OXFW stream/control backend: discovers stream formats, configures AV/C/CMP connections, initializes AMDTP AM824 streams, and handles duplex start/stop and lock state.
- Important symbols: rate tables `oxfw_rate_table[]`/`avc_stream_rate_table[]`; `set_stream_format()`, `keep_resources()`, `snd_oxfw_stream_reserve_duplex()`, `snd_oxfw_stream_start_duplex()`, `snd_oxfw_stream_discover()`, `snd_oxfw_stream_parse_format()`.
- Dependencies: AV/C commands from `oxfw-command.c`, CMP connections, AMDTP AM824, stream-format arrays, and quirk flags from `oxfw.h`.
- Integration role: Core of the OXFW driver; all PCM/MIDI behavior rests on discovered or assumed AV/C formats and the resulting CMP/AMDTP setup.
- Risks: Many quirk-dependent branches alter transport semantics (`CIP_UNAWARE_SYT`, blocking mode, wrong DBS, DBC interpretation); `assume_stream_formats()` fabricates formats when LIST is unsupported, which is pragmatic but lossy.
- Study notes: The parser only supports AM824 compound formats containing PCM and MIDI; unsupported stream-content types are rejected early with `-ENXIO`.

## `sources/bpf-next/sound/firewire/oxfw/oxfw.c`
- Purpose: Top-level OXFW FireWire driver: card naming, quirk detection, stream discovery, probe/remove/bus-reset, and model table.
- Important symbols: vendor/model IDs and `compat_info`; `name_card()` reads config ROM strings and firmware ID; `detect_quirks()` applies vendor/model-specific behavior such as speaker controls, Stanton transaction mode, TASCAM extra MIDI ports, or timing/format quirks; `oxfw_probe()` composes discovery, subdevice creation, and hwdep/proc registration.
- Dependencies: All OXFW submodules plus FireWire config-ROM/FCP helpers.
- Integration role: Composition root and quirk router for a heterogeneous family of OXFW970/971-based devices.
- Risks: `oxfw->spec` is reused for different quirk-private structs (`fw_spkr`, `fw_scs1x`), so its meaning is contextual; many behaviors depend on vendor/model strings or config ROM contents rather than stricter protocol probing.
- Study notes: Bus reset handling restarts FCP state, aborts active streams, and re-registers Stanton async addresses when needed.

## `sources/bpf-next/sound/firewire/oxfw/oxfw.h`
- Purpose: Shared declarations for OXFW driver modules.
- Important symbols: quirk bitmask enum `snd_oxfw_quirk`; `struct snd_oxfw` with stream-format caches, CMP connections, lock state, and `void *spec`; AV/C helper prototypes and stream management APIs; `struct snd_oxfw_stream_formation`.
- Dependencies: ALSA, FireWire, FCP, packets buffer, ISO resources, AM824, CMP.
- Integration role: Internal ABI for OXFW compilation units; quirk flags steer packetization, format discovery, and extra device-specific control layers.
- Risks: `spec` is typeless and overloaded; `tx_stream_formats`/`rx_stream_formats` are fixed-size arrays with NULL termination assumptions across the codebase.
- Study notes: `SND_OXFW_STREAM_FORMAT_ENTRIES` is an arbitrary cap used both for discovery and hw-constraint derivation.

## `sources/bpf-next/sound/firewire/packets-buffer.c`
- Purpose: Generic helper to allocate/cache a set of FireWire packet buffers across pages.
- Important symbols: `iso_packets_buffer_init()` allocates packet descriptor array, initializes `fw_iso_buffer`, and maps each logical packet to a page/offset; `iso_packets_buffer_destroy()` frees both layers.
- Dependencies: FireWire ISO buffer API, kernel allocation helpers, page math.
- Integration role: Reusable lower-level utility for stream implementations that need per-packet buffer bookkeeping.
- Risks: Assumes `packet_size` fits at least once per page; packet pointers are derived from page mappings and must not outlive `fw_iso_buffer`.
- Study notes: Packet size is cache-line aligned before layout, so DMA-visible packet spacing may exceed nominal payload size.

## `sources/bpf-next/sound/firewire/packets-buffer.h`
- Purpose: Declares the packet-buffer helper abstraction.
- Important symbols: `struct iso_packets_buffer` wraps `fw_iso_buffer` plus an array of `{buffer, offset}` packet descriptors; init/destroy prototypes.
- Dependencies: DMA mapping and FireWire core headers.
- Integration role: Public internal header consumed by FireWire sound transport code.
- Risks: No capacity field in the struct; callers must track packet count themselves.
- Study notes: Offsets are stored separately from virtual pointers, matching FireWire DMA APIs that often need both.

## `sources/bpf-next/sound/firewire/tascam/Makefile`
- Purpose: Kbuild manifest for the TASCAM FireWire driver module.
- Important symbols/configuration: Aggregates `tascam-proc.o`, `amdtp-tascam.o`, stream/pcm/hwdep/transaction/midi/core sources into `snd-firewire-tascam.o`, built under `CONFIG_SND_FIREWIRE_TASCAM`.
- Dependencies: Standard Kbuild composite-object rules.
- Integration role: Defines the driver’s compiled feature set.
- Risks: None beyond normal object-list completeness.
- Study notes: `amdtp-tascam.o` is the protocol-specific data-path implementation distinct from the generic stream/session code.

## `sources/bpf-next/sound/firewire/tascam/amdtp-tascam.c`
- Purpose: Implements the TASCAM-specific AMDTP payload format for PCM and in-band status messages.
- Important symbols: `struct amdtp_tscm`; `amdtp_tscm_set_parameters()` sets data-channel count, adding 2 extra channels on incoming stream; `write_pcm_s32()`/`read_pcm_s32()` marshal 24-bit-in-32-bit PCM; `read_status_messages()` caches control/status words and queues hwdep change events; `amdtp_tscm_init()` selects format code and context payload processor.
- Dependencies: Generic AMDTP stream engine, PCM runtime buffers, `struct snd_tscm` state queue/hwdep.
- Integration role: Transport/data-plane implementation consumed by `tascam-stream.c`.
- Risks: Status event filtering uses hard-coded index/mask rules; queue insertion has no full-queue handling; packet layout assumptions are device-specific.
- Study notes: Incoming tx packets carry both PCM and device state; the first data channel is treated as an event counter in capture direction.

## `sources/bpf-next/sound/firewire/tascam/tascam-hwdep.c`
- Purpose: Hwdep interface for TASCAM lock notifications, cached device-state reads, and queued control-change events parsed from streaming packets.
- Important symbols: `hwdep_read()` multiplexes lock-status events and queued `snd_firewire_tascam_change` records; `tscm_hwdep_state()` copies the entire cached `state[]`; ioctl handlers add `SNDRV_FIREWIRE_IOCTL_TASCAM_STATE`.
- Dependencies: Shared queue and state cache filled by `amdtp-tascam.c`, ALSA hwdep APIs, lock counters.
- Integration role: Main userspace control/status observability path for this driver.
- Risks: Queue wrap/overflow handling is minimal; read path releases/reacquires spinlock around user copies and depends on queue indices staying coherent.
- Study notes: Event payloads are prefixed with a single type field, then one or more queued change records.

## `sources/bpf-next/sound/firewire/tascam/tascam-midi.c`
- Purpose: ALSA rawmidi frontend for TASCAM devices using asynchronous FireWire transactions for output and in-stream received messages for input.
- Important symbols: playback open initializes `snd_fw_async_midi_port`; drain waits for async port completion; capture trigger stores receiving substream pointers; playback trigger starts async port worker.
- Dependencies: `snd_fw_async_midi_port_*` helpers from `tascam-transaction.c`, rawmidi API, and `tx_midi_substreams[]` used by the async receive handler.
- Integration role: Bridges ALSA MIDI to the driver’s FireWire async transaction layer.
- Risks: Playback trigger only starts the worker on `up`; no explicit stop path beyond drain/close state changes. Correctness depends on `snd_fw_async_midi_port_finish()` on drain/close usage.
- Study notes: Port counts come directly from model spec and include only hardware ports in naming/comments.

## `sources/bpf-next/sound/firewire/tascam/tascam-pcm.c`
- Purpose: ALSA PCM frontend for TASCAM devices with fixed channel counts derived from model capabilities and optional ADAT/SPDIF.
- Important symbols: `pcm_init_hw_params()` computes fixed channel count and exposes four sample rates; `pcm_open()` pins rate/period/buffer when clock is external or another substream is active; `pcm_hw_params()` reserves duplex session; prepare/trigger/pointer/ack map to AMDTP domain helpers.
- Dependencies: `snd_tscm_stream_*`, `amdtp_tscm_add_pcm_hw_constraints()`, and model spec from `tascam.h`.
- Integration role: ALSA-facing layer above the TASCAM duplex stream/session manager.
- Risks: Like MOTU, correctness depends on `substreams_counter` staying aligned with ALSA state transitions; only rates up to 96 kHz are advertised even though logic elsewhere encodes double-rate handling explicitly.
- Study notes: Channel count is fixed per model and direction, unlike OXFW/MOTU where runtime interface mode can change available channels.

## `sources/bpf-next/sound/firewire/tascam/tascam-proc.c`
- Purpose: Procfs firmware-version diagnostics for TASCAM devices.
- Important symbols: `proc_read_firmware()` reads four firmware/hardware registers and prints decoded values; `snd_tscm_proc_init()` installs `/proc/asound/.../firewire/firmware`.
- Dependencies: Raw FireWire quadlet transactions and ALSA info helpers.
- Integration role: Simple debug/inspection node for device firmware identity.
- Risks: No locking; read failures silently abort output.
- Study notes: Hardware version uses the upper 16 bits of the final register, unlike the others which print low 16-bit version plus raw hex.

## `sources/bpf-next/sound/firewire/tascam/tascam-stream.c`
- Purpose: TASCAM session/stream backend: clock read/write, channel enablement, register-based session start/stop, iso resource allocation, and AMDTP domain control.
- Important symbols: `get_clock()` polls clock-status register with retries; `set_clock()` encodes base rate/multiplier and writes multiplex mode; `enable_data_channels()`, `set_stream_formats()`, `begin_session()`, `finish_session()` program device registers; `snd_tscm_stream_reserve_duplex()` and `...start_duplex()` handle reconfiguration and long TX init skip after rate changes.
- Dependencies: Raw `snd_fw_transaction()`, `fw_iso_resources`, AMDTP TASCAM helpers, and model spec channel counts.
- Integration role: Central shared transport backend for TASCAM PCM/MIDI/hwdep paths.
- Risks: Several register writes are marked “unknown purpose” or “little conviction”; session sequencing is device-specific and fragile; update/reset path only aborts PCM streams and depends on later re-registration.
- Study notes: RX stream always reserves at `SCODE_400`, while TX uses device max speed, an observed hardware asymmetry.

## `sources/bpf-next/sound/firewire/tascam/tascam-transaction.c`
- Purpose: Handles TASCAM async MIDI receive registration plus async MIDI transmit packetization and scheduling.
- Important symbols: `calculate_message_bytes()` classifies MIDI status bytes; `fill_message()` packs ALSA rawmidi bytes into 4-byte FireWire quadlets with labels and running-status/SysEx handling; `midi_port_work()` schedules timed outgoing transactions; `handle_midi_tx()` decodes incoming quadlets from the device; `snd_tscm_transaction_register/reregister/unregister()` manage handler address and device LED/messaging registers.
- Dependencies: FireWire async request APIs, workqueues, rawmidi transmit/receive helpers, TASCAM register offsets.
- Integration role: Async control-plane companion to streaming transport, enabling separate MIDI ingress/egress.
- Risks: MIDI framing/state machine is intricate; SysEx handling returns `0` in some partial cases to reschedule later; unregister path writes zeroed registers without checking errors.
- Study notes: Outgoing timing is rate-limited to MIDI baud (`31250`) using `next_ktime`, not just workqueue throughput.

## `sources/bpf-next/sound/firewire/tascam/tascam.c`
- Purpose: Top-level TASCAM driver: model identification from config ROM, probe/remove/update, and subdevice creation.
- Important symbols: `model_specs[]` for `FW-1884`, `FW-1082`, `FW-1804`; `identify_model()` extracts an 8-byte model string from specific ROM words and chooses the spec; `snd_tscm_probe()` initializes transaction, streams, procfs, PCM, MIDI, hwdep; device ID table matches vendor/specifier/version.
- Dependencies: All TASCAM submodules and FireWire/ALSA core.
- Integration role: Composition root and model selector for the TASCAM FireWire family.
- Risks: Model detection depends on config ROM layout at fixed indexes 28/29; unsupported FE-8 is deliberately excluded despite overlapping register support.
- Study notes: Update path combines transaction re-registration with stream abort/update under mutex, reflecting that bus reset clears device-side async address registers.

## `sources/bpf-next/sound/firewire/tascam/tascam.h`
- Purpose: Shared declarations for the TASCAM FireWire driver.
- Important symbols: `struct snd_tscm_spec`, `struct snd_fw_async_midi_port`, `struct snd_tscm`, register-offset constants, `enum snd_tscm_clock`, and public APIs for stream/transaction/proc/PCM/MIDI/hwdep creation.
- Dependencies: ALSA, FireWire, AMDTP, ISO resources, UAPI structs for TASCAM hwdep events.
- Integration role: Internal ABI tying together transport, frontend, and async MIDI code.
- Risks: Queue sizes and MIDI port maxima are fixed compile-time caps; async MIDI helpers rely on callers honoring lifecycle ordering (`run`/`finish`).
- Study notes: The header documents unsupported FE-8 control messaging registers, giving useful context for why the driver stops at FW-1884/1082/1804.

## `sources/bpf-next/sound/hda/Kconfig`
- Purpose: Top-level Kconfig menu wrapper for HD-audio subsystem pieces.
- Important symbols/configuration: Includes `common`, `controllers`, `codecs`, and `core` sub-Kconfigs under `menu "HD-Audio"`.
- Dependencies: Kconfig include mechanism.
- Integration role: Aggregates HD-audio configuration surface in one menu block.
- Risks: None in code terms; ordering only affects menu presentation.
- Study notes: `controllers` is sourced before `core` here, while Makefile order differs for link/probe reasons.

## `sources/bpf-next/sound/hda/Makefile`
- Purpose: Kbuild aggregation for HD-audio subdirectories.
- Important symbols/configuration: Always builds `core/`; conditionally builds `common/`, `codecs/`, `controllers/` under `CONFIG_SND_HDA`; comment notes controllers must be linked last so codec drivers hook before PCI probe when built-in.
- Dependencies: Kbuild directory recursion.
- Integration role: Encodes link-order dependency important for built-in initialization behavior.
- Risks: Reordering could change probe/hook timing for built-in kernels.
- Study notes: This file documents a subtle build-time integration contract absent from Kconfig.

## `sources/bpf-next/sound/hda/codecs/Kconfig`
- Purpose: Kconfig definitions for legacy and generic HD-audio codec drivers plus subordinate codec families.
- Important symbols/configuration: Individual `config SND_HDA_CODEC_*` entries mostly `select SND_HDA_GENERIC`; `SND_HDA_CODEC_CA0132_DSP` additionally selects firmware/DSP loader support; repeated comment blocks warn about autoloading when codec support is modular but core is built-in.
- Dependencies: `if SND_HDA` gate, Kconfig `select`, and nested sources for `realtek`, `cirrus`, `hdmi`, `side-codecs`.
- Integration role: User-visible feature gating and dependency expression for codec driver build composition.
- Risks: `select` chains can force in generic support unexpectedly; DSP support implies external firmware requirement not enforced by build itself.
- Study notes: `SND_HDA_GENERIC_LEDS` is an internal bool used to conditionally pull LED support into the generic parser.

## `sources/bpf-next/sound/hda/codecs/Makefile`
- Purpose: Kbuild rules for HD-audio codec objects and subdirectories.
- Important symbols/configuration: `subdir-ccflags-y += -I$(src)/../common`; defines per-codec composite objects such as `snd-hda-codec-ca0132-y := ca0132.o`; recurses into codec family subdirs; conditionally links codec objects under their `CONFIG_SND_HDA_CODEC_*` symbols.
- Dependencies: Kbuild object lists and the common include directory.
- Integration role: Concrete build mapping from Kconfig symbols to codec object files and subtrees.
- Risks: Build/link composition is spread between this file and nested subdirs; the extra include path is required shared compile context for codec sources.
- Study notes: Generic codec parser is built as its own module/object (`snd-hda-codec-generic.o`) and is a dependency target for many specific codecs.
