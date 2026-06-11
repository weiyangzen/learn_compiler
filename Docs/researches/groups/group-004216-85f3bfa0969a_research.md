## `sources/bpf-next/sound/firewire/digi00x/digi00x-pcm.c`
- Purpose: ALSA PCM front-end for Digi 002/003 capture/playback. It translates ALSA open/prepare/trigger/pointer/ack operations into duplex AMDTP stream control.
- Important symbols/configuration: `hw_rule_rate()`/`hw_rule_channels()` tie valid sample rates to channel counts via `snd_dg00x_stream_rates[]` and `snd_dg00x_stream_pcm_channels[]`. `pcm_init_hw_params()` fixes format to `SNDRV_PCM_FMTBIT_S32`, channels to 10..18, and rates to 44.1/48/88.2/96 kHz.
- Dependencies/integration: Relies on `snd_dg00x_stream_*()` for clock/rate reservation and stream lifetime, `amdtp_dot_*()` for packet-format-specific constraints/reset, and `amdtp_domain_*()` for pointer/ack paths. `snd_dg00x_create_pcm_devices()` binds one capture and one playback substream to the card.
- Risks: `substreams_counter` is incremented in `pcm_hw_params()` only from `OPEN` state and decremented in `pcm_hw_free()` only after transition away from `OPEN`; correctness depends on ALSA state sequencing. Open-time clock checks can force fixed rate/period/buffer constraints, so user-visible capabilities are dynamic.
- Study notes: Duplex is started from both prepare paths, but playback additionally resets DOT state with `amdtp_dot_reset()`. The driver treats external/non-internal clock as a hard limiter on runtime rate choice.

## `sources/bpf-next/sound/firewire/digi00x/digi00x-proc.c`
- Purpose: Exposes read-only `/proc/asound/.../firewire/clock` diagnostics for Digi devices.
- Important symbols/configuration: `get_optical_iface_mode()` reads `DG00X_OFFSET_OPT_IFACE_MODE`. `proc_read_clock()` reports optical mode, local sampling rate, clock source, external clock detect state, and external rate when applicable.
- Dependencies/integration: Uses low-level `snd_fw_transaction()` plus higher-level `snd_dg00x_stream_get_*()` helpers. `snd_dg00x_proc_init()` builds the `firewire/clock` proc tree under the card.
- Risks: Array lookups for `optical_name[mode]` and `source_name[clock]` assume hardware returns valid enums; bad register contents would be filtered only if upstream helpers reject them.
- Study notes: This file is diagnostic only; no mutable controls are exported.

## `sources/bpf-next/sound/firewire/digi00x/digi00x-stream.c`
- Purpose: Core duplex streaming/resource manager for Digi 002/003. It owns rate/clock register I/O, isochronous resource allocation, session start/stop, and kernel/user stream locking.
- Important symbols/configuration: `snd_dg00x_stream_rates[]` and `snd_dg00x_stream_pcm_channels[]` encode supported rates and per-rate PCM channel counts. `READY_TIMEOUT_MS` is 200 ms. Register helpers access `DG00X_OFFSET_*` addresses for local/external rate and clock source.
- Dependencies/integration: Uses `snd_fw_transaction()` for device registers, `fw_iso_resources_*()` for channels/bandwidth, `amdtp_dot_*()` to parameterize RX/TX streams, and `amdtp_domain_*()` to start synchronized duplex streaming. Called from PCM and driver probe/update/remove paths.
- Risks: `finish_session()` ignores transaction failures; error recovery assumes best-effort hardware cleanup. `snd_dg00x_stream_start_duplex()` only checks RX running state before adding both streams, so partial-failure recovery depends on `amdtp_domain_stop()` plus session teardown. External-rate read returning `-EBUSY` is treated as desync.
- Study notes: `reserve_duplex()` changes device sample rate only when the first substream appears or the requested rate differs. Locking is split: `mutex` protects stream configuration; `spinlock` protects `dev_lock_count` and hwdep notifications.

## `sources/bpf-next/sound/firewire/digi00x/digi00x-transaction.c`
- Purpose: Registers a FireWire async address handler so the device can send unsolicited 32-bit messages to the driver.
- Important symbols/configuration: `snd_dg00x_transaction_register()` allocates a 4-byte handler in `0xffffe0000000..0xffffe000ffff`. `snd_dg00x_transaction_reregister()` writes the host node ID plus handler address to `DG00X_OFFSET_MESSAGE_ADDR`.
- Dependencies/integration: Uses FireWire core address handlers and `snd_fw_transaction()`. The only message path shown stores the received quadlet in `dg00x->msg` and wakes `hwdep_wait`.
- Risks: Message semantics are still “unknown”; the driver only preserves raw value. If `reregister` fails after handler installation, unregister cleanup is required and is implemented.
- Study notes: `handle_message()` acknowledges every request with `RCODE_COMPLETE` before filtering offset.

## `sources/bpf-next/sound/firewire/digi00x/digi00x.c`
- Purpose: Top-level module/driver glue for Digi 002/003 card lifecycle.
- Important symbols/configuration: Matches Digidesign vendor `0x00a07e`, console/rack model IDs, and spec version `0x000001`. `name_card()` derives ALSA card strings from FireWire CSR model text and GUID.
- Dependencies/integration: Probe sequence is `snd_card_new()` -> init locks/state -> `snd_dg00x_stream_init_duplex()` -> proc/PCM/MIDI/hwdep creation -> async transaction registration -> `snd_card_register()`. Update re-registers async address and refreshes stream resources under mutex.
- Risks: `snd_dg00x_update()` ignores errors from `snd_dg00x_transaction_reregister()`. Removal depends on `snd_card_free()` blocking until ALSA character devices are gone.
- Study notes: Console-vs-rack distinction is stored as `is_console`, presumably for other files such as MIDI/hwdep behavior.

## `sources/bpf-next/sound/firewire/digi00x/digi00x.h`
- Purpose: Shared ABI/internal header for the Digi driver family subset shown here.
- Important symbols/configuration: `struct snd_dg00x` aggregates ALSA card, FireWire unit, duplex AMDTP streams/resources, stream counters, hwdep lock state, async message handler, console flag, and `amdtp_domain`. Register offsets under `DG00X_ADDR_BASE` define the device control map.
- Dependencies/integration: Pulls in ALSA core/PCM/rawmidi/hwdep headers plus shared FireWire helpers `lib.h`, `iso-resources.h`, and `amdtp-stream.h`. Declares `amdtp_dot_*()` hooks implemented elsewhere.
- Risks: Several offsets are documented as unknown or partially known; register-level code elsewhere relies on these magic values.
- Study notes: Enumerations are compact and reused for proc/PCM rule logic, so invalid hardware register values need guarding in callers.

## `sources/bpf-next/sound/firewire/fcp.c`
- Purpose: Generic Function Control Protocol / AV/C helper layer for FireWire audio drivers, including synchronous request/response matching and a few common AV/C commands.
- Important symbols/configuration: `avc_general_set_sig_fmt()`, `avc_general_get_sig_fmt()`, and `avc_general_get_plug_info()` build 8-byte AV/C frames. `fcp_avc_transaction()` retries up to `ERROR_RETRIES` with `FCP_TIMEOUT_MS` 125 ms and supports deferred/interim responses via `STATE_DEFERRED`.
- Dependencies/integration: Uses shared `snd_fw_transaction()` to send FCP command writes to `CSR_FCP_COMMAND`; receives responses through a global FireWire address handler registered at module init. Depends on `amdtp_rate_table[]` from the AMDTP layer for SFC/rate conversion.
- Risks: The transaction list is global across all units, so response matching correctness depends on generation/node ID plus selected command bytes. Deferred responses are polled with repeated timeout windows, not an explicit protocol completion deadline.
- Study notes: `response_match_bytes` is the key design choice: callers prefill bytes in the response buffer that must match the returning frame.

## `sources/bpf-next/sound/firewire/fcp.h`
- Purpose: Public header for the FCP/AV/C helper API.
- Important symbols/configuration: Exposes `AVC_PLUG_INFO_BUF_BYTES`, `enum avc_general_plug_dir`, the three AV/C helpers, `fcp_avc_transaction()`, and `fcp_bus_reset()`.
- Dependencies/integration: Meant for other FireWire ALSA drivers needing AV/C transport without reimplementing response matching.
- Risks: The header itself is thin; callers must understand the response-matching contract of `fcp_avc_transaction()`.
- Study notes: No private state is exposed, only the transaction API surface.

## `sources/bpf-next/sound/firewire/fireface/Makefile`
- Purpose: Kbuild object composition for the Fireface driver module.
- Important symbols/configuration: Builds `snd-fireface.o` from common core, transaction, MIDI/PCM/hwdep, protocol variants, and `amdtp-ff.o`; gated by `CONFIG_SND_FIREFACE`.
- Dependencies/integration: Reveals major code split: generic driver core plus “former” and “latter” protocol implementations.
- Risks: None in logic; useful for mapping which compilation units participate in the module.
- Study notes: Module naming here is `snd-fireface`, but ALSA card strings later use `Fireface`.

## `sources/bpf-next/sound/firewire/fireface/amdtp-ff.c`
- Purpose: Fireface-specific AMDTP payload formatter/parser for 32-bit PCM over device-specific packet layout.
- Important symbols/configuration: `struct amdtp_ff` stores `pcm_channels`. `amdtp_ff_set_parameters()` sets the channel count and calls generic `amdtp_stream_set_parameters(..., data_channels, 1)`. PCM samples are effectively 24-bit payload in 32-bit words, enforced by `snd_pcm_hw_constraint_msbits(..., 24)`.
- Dependencies/integration: Hooks into the generic AMDTP engine via `amdtp_stream_init()` with `CIP_BLOCKING | CIP_UNAWARE_SYT | CIP_NO_HEADER`. `process_it_ctx_payloads()`/`process_ir_ctx_payloads()` are the runtime callbacks used by Fireface stream management.
- Risks: Read path masks to `0xffffff00`; lowest byte is dropped, so callers must treat the format as 24-bit-in-32-bit. Channel count changes are forbidden while the stream is running.
- Study notes: Playback writes silence explicitly when no PCM substream is attached, keeping packet cadence stable.

## `sources/bpf-next/sound/firewire/fireface/ff-hwdep.c`
- Purpose: ALSA hwdep control/event endpoint for Fireface devices.
- Important symbols/configuration: Supports `SNDRV_FIREWIRE_IOCTL_GET_INFO`, `LOCK`, and `UNLOCK`. `hwdep_read()` multiplexes lock-state events and protocol-specific message events exposed through `ff->spec->protocol->has_msg()` / `copy_msg_to_user()`.
- Dependencies/integration: Consumes `ff->hwdep_wait`, `dev_lock_count`, and protocol-specific message callbacks. `snd_ff_create_hwdep_devices()` registers `SNDRV_HWDEP_IFACE_FW_FIREFACE`.
- Risks: Message delivery intentionally drops the spinlock before touching userspace, so protocol callback implementations must tolerate that reentrancy model. Lock state `-1` is reserved for userland-exclusive lock.
- Study notes: The file is generic over protocol families; FF400 uses it for signal-level message delivery, while others may have no extra async messages.

## `sources/bpf-next/sound/firewire/fireface/ff-midi.c`
- Purpose: ALSA rawmidi front-end for Fireface MIDI ports.
- Important symbols/configuration: Capture open/close are no-ops; playback open initializes per-port SysEx/error state and stores the substream in `rx_midi_substreams`. Trigger handlers wire ALSA substreams to async TX/RX work state.
- Dependencies/integration: Works with `ff-transaction.c` async request machinery and protocol `fill_midi_msg()`/`handle_msg()` implementations. Port counts come from `ff->spec`.
- Risks: Naming is slightly counterintuitive: `tx_midi_substreams` are fed by incoming device messages, while `rx_midi_substreams` drive outbound async writes. Understanding direction requires following transaction code, not variable names alone.
- Study notes: Playback close cancels queued work synchronously to avoid use-after-free on substreams.

## `sources/bpf-next/sound/firewire/fireface/ff-pcm.c`
- Purpose: ALSA PCM implementation for Fireface hardware.
- Important symbols/configuration: Dynamic channel/rate constraints are derived from `ff->spec->{pcm_capture_channels,pcm_playback_channels}` and `snd_ff_stream_get_multiplier_mode()`. Format is always `SNDRV_PCM_FMTBIT_S32`.
- Dependencies/integration: Calls into `snd_ff_stream_*()` for reserve/start/stop/locking, `amdtp_ff_add_pcm_hw_constraints()` for sample-width rules, and protocol `get_clock()` indirectly via stream code/open-time checks.
- Risks: Open-time rate restrictions differ for internal vs external clock. For internal clock with already-reserved substreams, period/buffer sizes are hard-fixed to domain state, which can surprise clients reopening the device.
- Study notes: This is structurally parallel to Digi/Fireworks PCM code but uses Fireface specs and protocol clock callbacks instead of direct register access.

## `sources/bpf-next/sound/firewire/fireface/ff-proc.c`
- Purpose: Minimal procfs diagnostics for Fireface.
- Important symbols/configuration: `snd_ff_proc_get_clk_label()` maps `enum snd_ff_clock_src` to display strings. Proc tree only exposes `firewire/status`, whose body is protocol-provided via `dump_status`.
- Dependencies/integration: Delegates all model-specific status formatting to `ff->spec->protocol->dump_status()`.
- Risks: Unknown clock-source enum values return `NULL`; dumpers must handle that.
- Study notes: This file is intentionally thin because the protocol split carries most status semantics.

## `sources/bpf-next/sound/firewire/fireface/ff-protocol-former.c`
- Purpose: Hardware protocol implementation for older Fireface models (FF800/FF400): clock parsing, resource/session control, status dumping, and async MIDI message handling.
- Important symbols/configuration: `parse_clock_bits()` decodes older register format. Separate FF800/FF400 address maps and session/resource logic are implemented (`FF800_*`, `FF400_*`). `former_fill_midi_msg()` packs outgoing MIDI bytes into little-endian quadlets.
- Dependencies/integration: Plugged into `struct snd_ff_protocol` as `snd_ff_protocol_ff800` and `snd_ff_protocol_ff400`. Uses `snd_fw_transaction()`, `fw_iso_resources_*()`, and Fireface stream state.
- Risks: Heavy dependence on magic registers and undocumented bitfields; many comments explicitly note unknown or makeshift behavior. FF800 resource allocation uses a device-returned TX isoc channel without marking `allocated`, so lifetime is asymmetric by design.
- Study notes: FF400 includes a custom message parser/queue for signal-level events delivered to hwdep. This file is the main place where model quirks are encoded.

## `sources/bpf-next/sound/firewire/fireface/ff-protocol-latter.c`
- Purpose: Protocol implementation for later Fireface models (UCX/UFX/802), covering clock decoding, resource/session control, status dumping, and a different MIDI message wire format.
- Important symbols/configuration: `parse_clock_bits()` branches by `unit_version` because UCX and UFX/802 encode sync status differently. `latter_fill_midi_msg()` handles short MIDI messages and SysEx fragmentation using a packed quadlet format.
- Dependencies/integration: Exported through `snd_ff_protocol_latter`; used by generic stream/transaction/hwdep code. Session registers live at `0xffff00000004` and nearby offsets.
- Risks: Several bitfields are documented as partially unidentified. `latter_allocate_resources()` waits for clock/rate change confirmation but does not sleep inside the polling loop shown here, so success relies on transaction latency/hardware timing. SysEx state is maintained per port in shared driver state.
- Study notes: Async incoming MIDI parsing infers byte count from status nybble and packed header nibble; this is protocol-specific and not generic FireWire MIDI.

## `sources/bpf-next/sound/firewire/fireface/ff-stream.c`
- Purpose: Generic duplex stream/resource lifecycle for Fireface, parameterized by protocol callbacks.
- Important symbols/configuration: `snd_ff_stream_get_multiplier_mode()` maps CIP sample-frequency codes to low/mid/high bandwidth modes. `finish_session()` always disables packet fetching after protocol `finish_session()`.
- Dependencies/integration: Uses `amdtp_ff_init()`/`amdtp_ff_set_parameters()`, `fw_iso_resources_*()`, `amdtp_domain_*()`, and protocol hooks for clock/resource/session/fetching operations. Called from PCM and MIDI paths.
- Risks: `snd_ff_stream_update_duplex()` aborts PCM streams on bus reset instead of transparently re-establishing them; clients must recover. Start logic assumes RX stream as the indicator for whether the duplex engine is active.
- Study notes: Compared with Digi, Fireface splits more hardware-specific behavior into `protocol` ops, leaving this file as a reusable state machine.

## `sources/bpf-next/sound/firewire/fireface/ff-transaction.c`
- Purpose: Async transaction and workqueue infrastructure for Fireface MIDI TX/RX and unsolicited device messages.
- Important symbols/configuration: `transmit_midi_msg()` enforces inter-message pacing via `next_ktime[port]` based on MIDI baud rate. `snd_ff_transaction_register()` allocates a suitable local address handler whose low 32 bits must be zero.
- Dependencies/integration: Outbound MIDI uses protocol `fill_midi_msg()` and `fw_send_request()`. Inbound async writes are acknowledged in `handle_msg()` and passed to protocol `handle_msg()`. Driver `update` must call `snd_ff_transaction_reregister()`.
- Risks: Allocation retries across many top-level address prefixes until a hardware-compatible offset is found. If a protocol-specific write address is misconfigured by userspace, inbound message handling may silently stop.
- Study notes: This is an async, callback-based path unlike Digi’s simpler synchronous register accesses.

## `sources/bpf-next/sound/firewire/fireface/ff.c`
- Purpose: Fireface module entry point, probe/remove/update, and static model/spec table.
- Important symbols/configuration: `spec_ff800`, `spec_ff400`, `spec_ucx`, and `spec_ufx_802` define PCM channel counts, MIDI port counts, protocol implementation, and async MIDI addressing. Device table matches all models with vendor/specifier `OUI_RME`.
- Dependencies/integration: Probe order is transaction registration first, then naming, stream init, proc, MIDI, PCM, hwdep, optional message parser allocation, and card registration.
- Risks: `snd_ff_update()` does not take the mutex before `snd_ff_stream_update_duplex()`, unlike Digi; it is a simpler abort-only path, but concurrent user operations must rely on lower-layer synchronization.
- Study notes: `model_id` is identical across entries; differentiation comes from `version` and `driver_data`.

## `sources/bpf-next/sound/firewire/fireface/ff.h`
- Purpose: Shared internal definitions for the Fireface driver family.
- Important symbols/configuration: `struct snd_ff` combines ALSA/FireWire handles, MIDI async state, duplex streams/resources, hwdep lock state, and optional protocol-private message parser. `struct snd_ff_protocol` is the central abstraction boundary.
- Dependencies/integration: Pulls in common helpers and exposes all internal entry points among Fireface compilation units. MIDI address/range fields in `struct snd_ff_spec` feed transaction registration.
- Risks: Fixed port-array sizes are capped at 2 via `SND_FF_IN_MIDI_PORTS` / `OUT`; specs exceeding that would not fit.
- Study notes: The protocol interface cleanly separates old/new hardware, making this header the best starting point for architectural orientation.

## `sources/bpf-next/sound/firewire/fireworks/Makefile`
- Purpose: Kbuild object list for the Fireworks driver module.
- Important symbols/configuration: Builds `snd-fireworks.o` from transaction/command/stream/proc/midi/pcm/hwdep/core objects; enabled by `CONFIG_SND_FIREWORKS`.
- Dependencies/integration: Highlights that Fireworks has its own transaction layer separate from generic FCP.
- Risks: None in runtime logic.
- Study notes: This module is more self-contained than Fireface because command transport is proprietary.

## `sources/bpf-next/sound/firewire/fireworks/fireworks.c`
- Purpose: Top-level driver for Echo/Loud/Gibson devices based on the Fireworks platform.
- Important symbols/configuration: Defines module parameters for ALSA card indices/IDs and response-buffer tuning (`resp_buf_size`, `resp_buf_debug`). `get_hardware_info()` populates card identity, supported rates, MIDI/PCM counts, meter topology, and firmware quirks from `snd_efw_hwinfo`.
- Dependencies/integration: Probe allocates an ALSA card under a global `devices_used` bitmap, sets up response buffering, registers the device instance with the transaction layer, fetches hardware info, initializes streaming/proc/MIDI/PCM/hwdep, then registers the card.
- Risks: Many runtime capabilities are trusted from firmware-reported hwinfo; the code validates upper bounds but otherwise adopts device-provided topology. `resp_buf_size` is clamped, but too-small values can still constrain user-visible hwdep response delivery.
- Study notes: This file is the capability-discovery hub for Fireworks; other units mainly consume the populated `struct snd_efw`.

## `sources/bpf-next/sound/firewire/fireworks/fireworks.h`
- Purpose: Internal shared definitions for the Fireworks driver.
- Important symbols/configuration: `struct snd_efw` holds transaction sequence state, quirks, PCM/MIDI capabilities, duplex streams plus CMP connections, meter topology, hwdep event queue, and response ring buffer pointers. `struct snd_efw_hwinfo` describes the firmware capability block layout.
- Dependencies/integration: Includes shared helpers `packets-buffer.h`, `iso-resources.h`, `amdtp-am824.h`, `cmp.h`, `lib.h`; declares command, transaction, stream, proc, MIDI/PCM, and hwdep interfaces.
- Risks: Packed firmware data structures and many device-specific enums mean endian/size correctness matters. Response buffer fields are manipulated concurrently under spinlock in transaction/hwdep paths.
- Study notes: This header is essential for understanding how proprietary command transport, AMDTP streaming, and hwdep response forwarding fit together.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_command.c`
- Purpose: Implements proprietary Fireworks command transactions used for hwinfo, transport mode, clock source, and sample-rate control.
- Important symbols/configuration: `efw_transaction()` builds a `struct snd_efw_transaction`, manages even kernel sequence numbers above `SND_EFW_TRANSACTION_USER_SEQNUM_MAX`, validates response header fields, and copies response params. Categories/commands are encoded with local enums (`EFC_CAT_*`, `EFC_CMD_*`).
- Dependencies/integration: Uses `snd_efw_transaction_run()` as the transport, and higher-level helpers like `snd_efw_command_get_hwinfo()` / `snd_efw_command_set_sampling_rate()` are consumed by probe, proc, and PCM open/reserve paths.
- Risks: Error reporting collapses all non-OK device status to `-EIO` after logging. `command_set_clock()` sleeps 150 ms after set because firmware may lag reads; callers inherit that synchronous delay.
- Study notes: The command format is big-endian and versioned; response `seqnum` handling is delegated to the lower transaction layer.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_hwdep.c`
- Purpose: hwdep interface for Fireworks, including both generic FireWire lock/info control and userland access to proprietary Fireworks command responses.
- Important symbols/configuration: `hwdep_read()` waits for either lock-state changes or queued response frames. `hwdep_write()` accepts user-supplied `struct snd_efw_transaction` buffers but rejects kernel-reserved sequence numbers.
- Dependencies/integration: Reads response frames from the ring buffer filled by `fireworks_transaction.c`; exposes interface type `SNDRV_HWDEP_IFACE_FW_FIREWORKS`.
- Risks: Multiple readers may observe overlapping but not identical response sequences; comments explicitly recommend a single reading thread. Buffer-space checks during read/write are strict and can return `-ENOSPC`/`-EINVAL`.
- Study notes: This file is unusual among ALSA hwdep implementations because it exposes raw device transaction traffic to userspace.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_midi.c`
- Purpose: ALSA rawmidi binding for Fireworks devices using AMDTP AM824 embedded MIDI.
- Important symbols/configuration: `midi_open()` grabs the stream lock, reserves duplex resources with rate 0, increments `substreams_counter`, and starts the stream immediately. Trigger functions attach substreams to `amdtp_am824_midi_trigger()`.
- Dependencies/integration: Uses the same duplex stream engine as PCM, so opening MIDI alone can start isochronous streaming.
- Risks: MIDI open/close manipulates the same `substreams_counter` as PCM; correctness depends on consistent counting across all client types.
- Study notes: Channel counts for MIDI come from hwinfo-discovered `midi_in_ports` / `midi_out_ports`, not static tables.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_pcm.c`
- Purpose: ALSA PCM implementation for Fireworks devices with rate-dependent channel counts.
- Important symbols/configuration: `freq_table[]` models three multiplier modes. `snd_efw_get_multiplier_mode()` maps a concrete rate to mode 0/1/2. Capture/playback formats are `AM824_IN_PCM_FORMAT_BITS` / `AM824_OUT_PCM_FORMAT_BITS`, not fixed `S32`.
- Dependencies/integration: Uses firmware-discovered supported rates and channel counts from `struct snd_efw`, command helpers for clock/rate reads, `snd_efw_stream_*()` for reservation/start/stop, and `amdtp_am824_add_pcm_hw_constraints()`.
- Risks: Runtime channel limits do not account for finer digital-interface restrictions mentioned in comments; blank PCM channels are expected to carry zeros. As in Digi, external clock or existing reservations can hard-fix rate/period/buffer choices at open time.
- Study notes: This file’s comments are valuable for protocol semantics: multiplier mode changes mostly affect digital I/O channel availability.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_proc.c`
- Purpose: Procfs diagnostics for Fireworks hardware, firmware info, meters, and transaction queue occupancy.
- Important symbols/configuration: Exposes `firewire/clock`, `firmware`, `meters`, and `queues`. `proc_read_phys_meters()` interprets grouped physical input/output meter topology from cached hwinfo and live meter reads.
- Dependencies/integration: Uses command helpers `snd_efw_command_get_hwinfo()`, `get_clock_source()`, `get_sampling_rate()`, and `get_phys_meters()`.
- Risks: In `proc_read_hwinfo()`, the “phys in grp” loop prints `phys_out_grps` fields instead of `phys_in_grps`; that looks like a likely reporting bug in proc output only.
- Study notes: `queues` reflects response ring-buffer occupancy, useful when studying hwdep/raw transaction flow.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_stream.c`
- Purpose: Duplex streaming/CMP connection manager for Fireworks devices.
- Important symbols/configuration: Initializes separate CMP connections for TX (`CMP_OUTPUT`) and RX (`CMP_INPUT`) plus AM824 streams. Several Fireworks-specific TX quirks are set on `efw->tx_stream.flags`, including `CIP_EMPTY_WITH_TAG0`, `CIP_DBC_IS_END_EVENT`, `CIP_SKIP_DBC_ZERO_CHECK`, and model/firmware-specific `CIP_UNALIGHED_DBC` / `CIP_WRONG_DBS`.
- Dependencies/integration: Uses CMP connection helpers, `amdtp_am824_*()`, command helpers to set transport mode and sampling rate, and ALSA PCM/MIDI clients through `substreams_counter`.
- Risks: `check_connection_used_by_others()` explicitly rejects external ownership of CMP resources, so coexistence with FFADO/JACK users is limited. Firmware-quirk flags are critical for packet validation; wrong identification would destabilize streaming.
- Study notes: This is the most protocol-heavy stream engine among the files shown because it must manage both Fireworks command control and CMP bus connections.

## `sources/bpf-next/sound/firewire/fireworks/fireworks_transaction.c`
- Purpose: Proprietary Fireworks response transport layer for both kernel-issued commands and userspace hwdep transaction traffic.
- Important symbols/configuration: Commands go to `MEMORY_SPACE_EFW_COMMAND`; responses arrive at `MEMORY_SPACE_EFW_RESPONSE`. `snd_efw_transaction_run()` waits on a per-transaction queue keyed by `seqnum + 1`. A global address handler demultiplexes kernel vs user responses by sequence-number range.
- Dependencies/integration: Works beneath `fireworks_command.c` and `fireworks_hwdep.c`; stores user responses into each device’s ring buffer via `copy_resp_to_buf()`. Driver init/exit register/unregister the global response handler.
- Risks: Response ring buffer overflow returns `RCODE_CONFLICT_ERROR` to the device and drops the frame. Kernel/user demux assumes kernel sequence numbers are strictly above the user maximum plus one.
- Study notes: This file is the clearest place to understand Fireworks’ custom transaction model and its coexistence with raw hwdep access.

## `sources/bpf-next/sound/firewire/isight.c`
- Purpose: Standalone ALSA capture/mixer driver for Apple iSight audio over FireWire.
- Important symbols/configuration: Fixed-format capture-only PCM at 48 kHz, 2-channel, `S16_BE`. Uses custom payload layout `struct audio_payload` with signature `"sght"`. Mixer exposes `Mic Capture Volume` and `Mic Capture Switch` backed by device registers.
- Dependencies/integration: Uses `iso_packets_buffer`, `fw_iso_resources`, low-level `snd_fw_transaction()`, and a raw `fw_iso_context` receive engine instead of AMDTP-domain helpers. Driver update path revalidates isoch resources after bus reset.
- Risks: Dropped-sample handling is based on the device’s `sample_total`; large discontinuities abort PCM with XRUN. Streaming setup must coordinate resource allocation, register programming, and context queueing manually, so failure paths are more intricate than AMDTP-based drivers.
- Study notes: This file is architecturally distinct from the other families; it is a direct isochronous receive driver plus simple mixer controls.

## `sources/bpf-next/sound/firewire/iso-resources.c`
- Purpose: Shared helper for allocating, updating, and freeing FireWire isochronous channel/bandwidth resources.
- Important symbols/configuration: `fw_iso_resources_allocate()` computes packet bandwidth from payload size and speed, adds bus-topology-derived overhead, waits up to one second after bus reset, then calls `fw_iso_resource_manage()`. `fw_iso_resources_update()` reclaims the same channel after reset.
- Dependencies/integration: Used broadly by Digi, Fireface, iSight, and likely MOTU/other drivers. Depends on FireWire core `fw_iso_resource_manage()` and card generation/gap count.
- Risks: Allocation/update are interruptible and bus-reset-sensitive; callers must handle `-ERESTARTSYS`, `-EAGAIN`, or resource exhaustion. Deallocation logs errors but otherwise cannot force recovery.
- Study notes: This helper abstracts a common pain point in FireWire audio drivers; understanding `generation` and `bandwidth_overhead` here helps explain bus-reset handling elsewhere.

## `sources/bpf-next/sound/firewire/iso-resources.h`
- Purpose: Public header for the isochronous resource helper.
- Important symbols/configuration: `struct fw_iso_resources` tracks channel mask, owning unit, mutex, allocated channel/bandwidth, overhead, generation, and allocation state.
- Dependencies/integration: Included by multiple driver families and stream managers.
- Risks: Callers are expected to set `channels_mask` after `fw_iso_resources_init()` if hardware supports only a subset of channels.
- Study notes: Small header, but the `allocated`/`generation` fields explain many update/free conditionals in callers.

## `sources/bpf-next/sound/firewire/lib.c`
- Purpose: Shared synchronous FireWire transaction wrapper with retry logic.
- Important symbols/configuration: `snd_fw_transaction()` derives node ID/generation from `fw_unit`, retries up to three times, honors `FW_FIXED_GENERATION` and `FW_QUIET`, and converts FireWire `rcode` failures to `-EAGAIN` or `-EIO`.
- Dependencies/integration: This is the lowest common helper used by nearly every driver file in the subset for register reads/writes and command transport.
- Risks: All non-permanent failures after retries collapse to `-EIO`, so higher-level code loses detailed `rcode` information. Correct memory ordering around generation/node ID depends on the `smp_rmb()` placement.
- Study notes: When reasoning about error handling in higher-level drivers, this function explains why many call sites only branch on `< 0` vs success.

## `sources/bpf-next/sound/firewire/lib.h`
- Purpose: Header for shared FireWire transaction helpers.
- Important symbols/configuration: Declares `FW_GENERATION_MASK`, `FW_FIXED_GENERATION`, `FW_QUIET`, `snd_fw_transaction()`, and inline `rcode_is_permanent_error()`.
- Dependencies/integration: Included throughout the subsystem for both synchronous and async transaction helpers.
- Risks: `rcode_is_permanent_error()` only treats type/address errors as permanent; other rcodes are assumed retryable.
- Study notes: Small but central utility header.

## `sources/bpf-next/sound/firewire/motu/Makefile`
- Purpose: Kbuild object list for the MOTU FireWire driver.
- Important symbols/configuration: Adds `-I$(src)` for `amdtp-motu.o`, builds core/protocol/transaction/stream/proc/pcm/midi/hwdep plus two DSP message parsers, under `CONFIG_SND_FIREWIRE_MOTU`.
- Dependencies/integration: Shows that MOTU has both register-DSP and command-DSP parser subcomponents.
- Risks: None in logic.
- Study notes: File layout suggests a protocol-version split plus extra parser helpers beyond basic stream control.

## `sources/bpf-next/sound/firewire/motu/amdtp-motu-trace.h`
- Purpose: Defines tracepoints for inspecting MOTU packet SPH timestamps and embedded message words.
- Important symbols/configuration: `TRACE_EVENT(data_block_sph)` and `TRACE_EVENT(data_block_message)` capture source/destination node IDs, data block count, and per-block extracted arrays. Helper prototypes `copy_sph()` and `copy_message()` are implemented in `amdtp-motu.c`.
- Dependencies/integration: Included with `CREATE_TRACE_POINTS` from `amdtp-motu.c`; relies on `struct amdtp_stream` and FireWire node metadata.
- Risks: Debug-only, but dynamic arrays scale with `data_blocks`, so enabling tracepoints can add noticeable overhead on active streams.
- Study notes: Useful when studying SPH-based timing reconstruction in the MOTU stream code.

## `sources/bpf-next/sound/firewire/motu/amdtp-motu.c`
- Purpose: MOTU-specific AMDTP packetizer/parser handling PCM, embedded MIDI, SPH timing cache, optional DSP message extraction, and tracepoints.
- Important symbols/configuration: `struct amdtp_motu` tracks PCM chunk layout, MIDI offsets/ports, per-port pacing interval, and a shared `amdtp_motu_cache`. `amdtp_motu_set_parameters()` computes `data_block_quadlets` from device packet format metadata. MIDI pacing uses `MIDI_BYTES_PER_SECOND 3093`.
- Dependencies/integration: Builds on generic `amdtp_stream_*()` and uses `snd_motu_*_dsp_message_parser_parse()` depending on device flags. SPH timestamps are cached from RX and rewritten on TX to preserve event timing.
- Risks: The packet format is dense and byte-offset driven; wrong `snd_motu_packet_format` metadata would corrupt PCM/MIDI parsing. Timing cache head/tail logic assumes producer/consumer cadence across duplex domains stays aligned.
- Study notes: This is the key MOTU transport file; the SPH cache mechanism is the distinctive behavior to understand first.

## `sources/bpf-next/sound/firewire/motu/motu-command-dsp-message-parser.c`
- Purpose: Parses embedded command-DSP meter fragments carried inside MOTU isochronous data blocks.
- Important symbols/configuration: `struct msg_parser` maintains parser state, fragment interval, fragment accumulation, and the resulting `snd_firewire_motu_command_dsp_meter`. Initialization sets `interval` based on sample-frequency code because not every data block carries meaningful message bytes at higher rates.
- Dependencies/integration: Called from `amdtp-motu.c` RX payload processing when the device spec has `SND_MOTU_SPEC_COMMAND_DSP`. Exposes `copy_meter()` for hwdep ioctl retrieval.
- Risks: State-machine correctness depends on detecting `VALUES_AT_IMAGE_END` as an image delimiter. Parser runs under a spinlock and processes every data block, so malformed fragments can stall meter refresh until the next end marker.
- Study notes: The parser reconstructs 64-bit rolling values from 8-bit fragments, then keeps only upper 32-bit meter words.

## `sources/bpf-next/sound/firewire/motu/motu-hwdep.c`
- Purpose: MOTU hwdep interface for lock events, notification messages, and DSP meter/parameter ioctls.
- Important symbols/configuration: `hwdep_read()` emits one of three event kinds: lock status, `SNDRV_FIREWIRE_EVENT_MOTU_NOTIFICATION`, or register-DSP change batches. Ioctls include generic info/lock/unlock plus MOTU-specific meter/parameter fetches.
- Dependencies/integration: Relies on `motu->msg`, `dev_lock_changed`, hwdep waitqueue, and either register-DSP or command-DSP message parsers based on device spec flags.
- Risks: Event multiplexing means readers must understand multiple payload formats from a single read interface. DSP events are only supported when the spec flags advertise the corresponding parser.
- Study notes: Compared with Fireface hwdep, MOTU exposes richer DSP-oriented ioctl surfaces.

## `sources/bpf-next/sound/firewire/motu/motu-midi.c`
- Purpose: ALSA rawmidi front-end for MOTU devices using the MOTU AMDTP MIDI path.
- Important symbols/configuration: MIDI open reserves/starts duplex streaming like Fireworks. Trigger handlers attach ALSA substreams to `amdtp_motu_midi_trigger()` for RX/TX directions. This implementation creates exactly one input and one output port.
- Dependencies/integration: Uses `snd_motu_stream_*()` and the `amdtp_motu` transport’s embedded MIDI support.
- Risks: Like other families, MIDI and PCM share one `substreams_counter`, so mixed-client lifetime bugs would surface here too. Port count is hardcoded to `1,1` in this file.
- Study notes: Simple wrapper; the interesting logic lives in `amdtp-motu.c` rather than here.
