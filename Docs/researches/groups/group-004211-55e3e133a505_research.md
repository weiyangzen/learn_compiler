## `sources/bpf-next/sound/core/seq/seq_memory.c`
- Purpose: sequencer event-cell pool manager plus helpers for variable-length event payloads (`SNDRV_SEQ_EVENT_LENGTH_VARIABLE`), including dump/expand, cell allocation, duplication, and pool lifecycle.
- Important symbols: `snd_seq_dump_var_event()`, `snd_seq_expand_var_event()`, `snd_seq_expand_var_event_at()`, `snd_seq_event_dup()`, `snd_seq_cell_free()`, `snd_seq_pool_init()/done()/new()/delete()`, internal `dump_var_event()` and `snd_seq_cell_alloc()`.
- Dependencies: `sound/seq_kernel.h` event layout/macros, Linux user-copy helpers, wait queues, spinlocks, atomics, and queue code that stores variable payloads as chained `snd_seq_event_cell`s.
- Integration role: sits on the hot path for queued SysEx/other variable events; converts between user pointer, kernel pointer, and chained-cell storage formats, and provides backpressure via pool watermarks and `output_sleep`.
- Risks/study notes: payload storage has three modes documented in-file and is central to understanding sequencer buffering; `snd_seq_expand_var_event_at()` computes a truncated `len` but calls `expand_var_event(..., count, ...)`, which looks harmless for chained/kernel-backed payloads but is a visible overread risk on the `SNDRV_SEQ_EXT_USRPTR` path; pool teardown busy-waits until `counter` reaches zero.

## `sources/bpf-next/sound/core/seq/seq_memory.h`
- Purpose: declarations and core data structures for sequencer memory pools and event cells.
- Important symbols/configuration: `union __snd_seq_event` aliases legacy and optional UMP packet layouts; `struct snd_seq_event_cell` carries one event plus pool linkage; `struct snd_seq_pool` holds contiguous storage, freelist head, accounting, wait queue, and lock.
- Dependencies: `sound/seq_kernel.h` for event types and `linux/poll.h`; `CONFIG_SND_SEQ_UMP` changes in-cell packet shape.
- Integration role: shared ABI-internal header for queueing, memory accounting, poll support, and UMP/legacy packet storage.
- Risks/study notes: comments describe the pool as a single contiguous allocation, which constrains growth strategy; `counter` is “cells in use” despite a misleading comment saying “cells free”.

## `sources/bpf-next/sound/core/seq/seq_midi.c`
- Purpose: generic ALSA sequencer-to-rawmidi bridge for hardware MIDI synth/rawmidi devices, exposing each rawmidi subdevice as a sequencer port.
- Important symbols/configuration: module params `output_buffer_size` and `input_buffer_size`; `struct seq_midisynth`; input callback `snd_midi_input_event()`; output path `event_process_midi()`; probe/remove via `snd_seq_midisynth_probe()` / `snd_seq_midisynth_remove()`.
- Dependencies: rawmidi core, sequencer kernel client APIs, `snd_midi_event_*` byte/event codec, sequencer device bus (`module_snd_seq_driver`).
- Integration role: creates one sequencer client per sound card, enumerates rawmidi subdevices into ports, opens/closes rawmidi streams on first/last subscription/use, and dispatches MIDI bytes as sequencer events or vice versa.
- Risks/study notes: probe error handling collapses several failure cases into `-ENOMEM`; a single `snd_midi_event` parser object is shared per port for both input encoding and output decoding, so understanding its state model matters when reasoning about duplex behavior.

## `sources/bpf-next/sound/core/seq/seq_midi_emul.c`
- Purpose: driver-independent MIDI state tracker/emulator for GM/GS/XG semantics over sequencer events.
- Important symbols: `snd_midi_process_event()`, `do_control()`, `note_off()`, `rpn()`, `nrpn()`, `sysex()`, `snd_midi_channel_set_clear()`, `snd_midi_channel_alloc_set()/free_set()`.
- Dependencies: sequencer events, `sound/seq_midi_emul.h` channel/op structures, MIDI controller constants from `asoundef.h`, and `snd_seq_expand_var_event()` for SysEx extraction.
- Integration role: lets hardware/software drivers keep channel/controller/program state and receive normalized callbacks (`note_on`, `note_off`, `control`, `nrpn`, `sysex`, etc.) without reimplementing common MIDI semantics.
- Risks/study notes: SysEx handling uses a fixed 64-byte stack buffer and ignores longer variable events if expansion does not fit; many event types intentionally fall through as unimplemented; RPN updates internal state but does not call a dedicated callback here.

## `sources/bpf-next/sound/core/seq/seq_midi_event.c`
- Purpose: byte-stream <-> sequencer-event codec for legacy MIDI messages, including running status, system messages, SysEx, 14-bit controls, and RPN/NRPN expansion.
- Important symbols: `snd_midi_event_new()/free()`, `snd_midi_event_encode_byte()`, `snd_midi_event_decode()`, `snd_midi_event_reset_encode()/reset_decode()`, `snd_midi_event_no_status()`, `status_event[]`, `extra_event[]`.
- Dependencies: `sound/seq_midi_event.h`, sequencer variable-event expansion, ALSA MIDI constants from `asoundef.h`, spinlocks for parser state.
- Integration role: used by rawmidi-facing code (`seq_midi.c`, `seq_virmidi.c`) to translate between byte streams and `snd_seq_event` packets.
- Risks/study notes: SysEx encode returns `ev->data.ext.ptr = dev->buf`, so consumers must treat the pointer as parser-owned scratch storage and copy/consume promptly; unsupported event types return `-ENOENT`; real-time messages bypass the main parser state and are emitted immediately.

## `sources/bpf-next/sound/core/seq/seq_ports.c`
- Purpose: sequencer client-port registry plus subscription/connect/disconnect logic and port attach/detach helpers for kernel clients.
- Important symbols: `snd_seq_port_use_ptr()`, `snd_seq_port_query_nearest()`, `snd_seq_create_port()`, `snd_seq_delete_port()/delete_all_ports()`, `snd_seq_set_port_info()/get_port_info()`, `snd_seq_port_connect()/disconnect()`, `snd_seq_event_port_attach()/detach()`.
- Dependencies: client manager, system notifications, module refcounting, list/rwsem/rwlock infrastructure, and callback hooks in `snd_seq_port_callback`.
- Integration role: central fanout point for sequencer addressing; owns port metadata, subscriber lists, first/last subscription callbacks, and deletion cleanup across both source and destination sides.
- Risks/study notes: design comment explicitly calls out linked-list lookup as suboptimal for clients with many ports; connection creation/removal is carefully ordered to avoid concurrent half-deletes; subscriber objects are dual-linked and refcounted across both endpoints.

## `sources/bpf-next/sound/core/seq/seq_ports.h`
- Purpose: internal port/subscriber structure definitions and public helpers for sequencer port management.
- Important symbols: `struct snd_seq_subscribers`, `struct snd_seq_port_subs_info`, `struct snd_seq_client_port`, `snd_seq_port_unlock`, `DEFINE_FREE(snd_seq_port, ...)`, connect/disconnect/query prototypes.
- Dependencies: sequencer kernel API, UMP conversion state (`sound/ump_convert.h`), and internal locking helpers from `seq_lock.h`.
- Integration role: shared contract between port management, client manager, dispatch paths, and UMP conversion.
- Risks/study notes: `snd_seq_client_port` mixes legacy port metadata, subscription state, and optional MIDI 2.0 per-channel conversion state (`midi2_bank[16]` under `CONFIG_SND_SEQ_UMP`), so it is more than a simple namespace object.

## `sources/bpf-next/sound/core/seq/seq_prioq.c`
- Purpose: timestamp-ordered event queue implemented as a linked-list priority queue, with FIFO ordering for equal timestamps unless priority flag requests front insertion.
- Important symbols: `snd_seq_prioq_new()/delete()`, `snd_seq_prioq_cell_in()/cell_out()`, `snd_seq_prioq_avail()`, `snd_seq_prioq_leave()`, `snd_seq_prioq_remove_events()`, timestamp comparison helpers.
- Dependencies: sequencer timers for tick/real-time comparisons and event-cell memory management for freeing removed entries.
- Integration role: backing queue primitive for `snd_seq_queue`, separately instantiated for tick-based and real-time events.
- Risks/study notes: insertion/removal is `O(n)` and guarded only by a single spinlock; the `count = 10000` loop breaker is a corruption guard; in `prioq_remove_cells()`, removing the tail sets `f->tail = cell->next` (NULL) instead of the previous node, which is a visible tail-maintenance bug when the queue still contains earlier elements.

## `sources/bpf-next/sound/core/seq/seq_prioq.h`
- Purpose: declarations for the sequencer priority queue abstraction.
- Important symbols: `struct snd_seq_prioq { head, tail, cells, lock; }` and the enqueue/dequeue/remove APIs.
- Dependencies: `seq_memory.h` for the queued cell type.
- Integration role: narrow interface used by queue/timer code to store scheduled events by absolute tick or real time.
- Risks/study notes: the API exposes only cell-based operations, so ownership/freeing remains coupled to the memory-pool layer.

## `sources/bpf-next/sound/core/seq/seq_queue.c`
- Purpose: global sequencer timing-queue manager, including allocation, ownership/permission checks, event enqueueing, timer control, queue dispatch, and cleanup on client exit.
- Important symbols: global `queue_list[]`, `snd_seq_queue_alloc()/delete()`, `queueptr()`, `snd_seq_enqueue_event()`, `snd_seq_check_queue()`, `snd_seq_queue_use()`, `snd_seq_control_queue()`, `snd_seq_queue_remove_cells()`.
- Dependencies: memory pools, priority queues, timers, client manager, FIFO/dispatch code, and proc info hooks.
- Integration role: each sequencer queue owns one timer plus separate tick/time priority queues; relative timestamps are converted to absolute on enqueue; timer events on the system timer port map into queue state transitions and broadcasts.
- Risks/study notes: dispatch work is capped by `MAX_CELL_PROCESSES_IN_QUEUE` to avoid unbounded drain in one pass; `check_lock`/`check_again` implements a non-reentrant queue pump; ownership checks distinguish persistent `locked` from transient kernel `klocked`.

## `sources/bpf-next/sound/core/seq/seq_queue.h`
- Purpose: queue structure and API declarations for the sequencer scheduling layer.
- Important symbols: `struct snd_seq_queue`, `SEQ_QUEUE_NO_OWNER`, `queuefree()`, `DEFINE_FREE(snd_seq_queue, ...)`, queue access/timer/use/control prototypes.
- Dependencies: memory, priority queue, timer, and lock helper headers; bitmap/list/interrupt kernel helpers.
- Integration role: shared internal definition for queue lifecycle, access control, user bitmap tracking, and timer association.
- Risks/study notes: `clients_bitmap` is the authoritative “users of this queue” state; `locked` and `klocked` must be read together to reason about mutability.

## `sources/bpf-next/sound/core/seq/seq_system.c`
- Purpose: internal sequencer “System” client that exposes timer control and announcement/broadcast ports.
- Important symbols: `snd_seq_system_broadcast()`, `snd_seq_system_notify()`, `snd_seq_system_client_init()/done()`, `event_input_timer()`, subscribe/unsubscribe counters for the announce port.
- Dependencies: sequencer kernel-client APIs, queue control (`snd_seq_control_queue()`), and exported system-event constants/macros in `seq_system.h`.
- Integration role: creates fixed ports `SNDRV_SEQ_PORT_SYSTEM_TIMER` and `SNDRV_SEQ_PORT_SYSTEM_ANNOUNCE`; timer-control events sent to the Timer port mutate queues, and client/port lifecycle events are broadcast via the Announce port.
- Risks/study notes: `snd_seq_system_notify()` rewrites the caller-supplied event header in place; broadcasts are suppressed unless the announce port has subscribers.

## `sources/bpf-next/sound/core/seq/seq_system.h`
- Purpose: declarations and convenience macros for the internal sequencer system client.
- Important symbols: `snd_seq_system_broadcast()`, `snd_seq_system_notify()`, `snd_seq_system_ump_notify()`, and the `snd_seq_system_client_ev_*` macros for client/port lifecycle events.
- Dependencies: `sound/seq_kernel.h`.
- Integration role: lightweight API layer used by port, queue, and UMP code to emit system notifications without open-coding the event types.
- Risks/study notes: `snd_seq_system_ump_notify()` intentionally reuses the same broadcast helper because `snd_seq_ev_ump_notify` is layout-compatible with `snd_seq_addr`.

## `sources/bpf-next/sound/core/seq/seq_timer.c`
- Purpose: ALSA-backed sequencer timer implementation handling tempo/PPQ/skew, current tick/real time, timer open/close/start/stop/continue, and interrupt-driven queue dispatch.
- Important symbols: `snd_seq_timer_new()/delete()`, `snd_seq_timer_defaults()`, `snd_seq_timer_set_tempo[_ppq]()`, `snd_seq_timer_set_position_*()`, `snd_seq_timer_set_skew()`, `snd_seq_timer_open()/close()`, `snd_seq_timer_start()/stop()/continue()`, `snd_seq_timer_get_cur_*()`.
- Dependencies: ALSA timer core, queue code (`snd_seq_check_queue()`), proc info, and default timer-selector globals declared in the header.
- Integration role: each sequencer queue owns one `snd_seq_timer`; the timer callback advances real/tick time and then drains ready events from the queue.
- Risks/study notes: only skew base `0x10000` is accepted; changing PPQ on a running timer is explicitly rejected; timer open falls back to the global system timer if the requested timer cannot be opened.

## `sources/bpf-next/sound/core/seq/seq_timer.h`
- Purpose: timer structure definitions, inline helpers for tick/time arithmetic, and timer API declarations.
- Important symbols: `struct snd_seq_timer_tick`, `struct snd_seq_timer`, `snd_seq_timer_update_tick()`, `snd_seq_compare_tick_time()`, `snd_seq_compare_real_time()`, `snd_seq_inc_real_time()`, `snd_seq_inc_time_nsec()`.
- Dependencies: `sound/timer.h` and `sound/seq_kernel.h`.
- Integration role: shared internal contract between the timer implementation and queue/prioq code.
- Risks/study notes: `snd_seq_sanity_real_time()` only normalizes `tv_nsec >= 1e9`; all callers in this subset use non-negative increments, so negative normalization is not handled here.

## `sources/bpf-next/sound/core/seq/seq_ump_client.c`
- Purpose: bind a UMP rawmidi endpoint to sequencer clients/ports, exposing one endpoint port plus one port per UMP group and forwarding UMP packets between rawmidi and the sequencer.
- Important symbols: `struct seq_ump_client`, `seq_ump_input_receive()`, `seq_ump_process_event()`, per-direction open/close helpers, `fill_port_info()`, `seq_ump_group_init()`, `create_ump_endpoint_port()`, notification callbacks in `seq_ump_ops`.
- Dependencies: `sound/ump.h`, rawmidi kernel APIs, sequencer device bus, kernel-client APIs, and system notifications for endpoint/block changes.
- Integration role: probe creates a sequencer kernel client per UMP endpoint, allocates group ports (1-based group mapping, endpoint port 0), publishes endpoint/block info through the sequencer client, and reacts to FB/EP/protocol changes.
- Risks/study notes: `update_port_infos()` only compares old/new `capability` and `name`, so pure changes in `direction`, `flags`, or other fields can be missed; `seq_ump_process_event()` writes raw bytes to rawmidi without checking short-write/error returns.

## `sources/bpf-next/sound/core/seq/seq_ump_convert.c`
- Purpose: bidirectional conversion between legacy ALSA sequencer events and UMP packets, including MIDI 1.0/MIDI 2.0 channel voice translation, system messages, bank/RPN/NRPN state tracking, SysEx7 packetization, and group filtering.
- Important symbols: scalar up/down-conversion helpers, `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, `snd_seq_ump_group_port()`, `cvt_ump_*` and `*_ev_to_ump_*` families, per-port `midi2_bank` state usage.
- Dependencies: `sound/ump.h`, `sound/ump_msg.h`, sequencer client/port internals, and `__snd_seq_deliver_single_event()` dispatch hooks.
- Integration role: compatibility layer between UMP-native endpoints/clients and legacy sequencer clients, including on-the-fly MIDI 1 <-> MIDI 2 adaptation when destination capabilities differ.
- Risks/study notes: unsupported message types are typically dropped silently (`return 0`); SysEx conversion is chunked carefully because UMP SysEx7 carries only 6 data bytes per packet; bank select and RPN/NRPN assembly rely on mutable per-channel state in destination ports, so ordering matters.

## `sources/bpf-next/sound/core/seq/seq_ump_convert.h`
- Purpose: declarations for UMP/legacy sequencer event conversion helpers.
- Important symbols: `snd_seq_deliver_from_ump()`, `snd_seq_deliver_to_ump()`, `snd_seq_ump_group_port()`.
- Dependencies: `seq_clientmgr.h` and `seq_ports.h`.
- Integration role: small interface boundary used by sequencer dispatch code to route events into or out of UMP-aware clients.
- Risks/study notes: the header exposes delivery-oriented APIs rather than pure conversion APIs, reflecting that conversion is tightly coupled to destination client/port capabilities and filters.

## `sources/bpf-next/sound/core/seq/seq_virmidi.c`
- Purpose: virtual rawmidi device backed by a sequencer client/port, allowing sequencer endpoints to appear as ordinary rawmidi devices.
- Important symbols: `snd_virmidi_init_event()`, `snd_virmidi_dev_receive_event()`, `snd_virmidi_event_input()`, input/output trigger/open/close functions, `snd_vmidi_output_work`, `snd_virmidi_dev_attach_seq()/detach_seq()`, `snd_virmidi_new()`.
- Dependencies: rawmidi core, sequencer kernel APIs, MIDI event codec, workqueues, and `sound/seq_virmidi.h`.
- Integration role: dispatch mode creates its own kernel sequencer client/port; input sequencer events are decoded into rawmidi receive buffers for all opened readers, and outgoing rawmidi bytes are encoded into sequencer events by a work item.
- Risks/study notes: dispatch-mode output is dropped when there are no sequencer subscribers; each opened file gets its own parser/state, which avoids cross-open stream interference; input-open allocates a parser with `bufsize=0` because that side only decodes sequencer events to bytes, not bytes to events.

## `sources/bpf-next/sound/core/seq_device.c`
- Purpose: ALSA sequencer device bus/driver framework that decouples card drivers from sequencer-specific drivers and supports module autoloading.
- Important symbols: `snd_seq_bus_type`, bus `match/probe/remove`, `snd_seq_device_new()`, `__snd_seq_driver_register()`, `snd_seq_driver_unregister()`, autoload helpers/work item, and `snd_seq_device_load_drivers()`.
- Dependencies: Linux device model, ALSA card/device management, sequencer driver/device types, optional procfs support, and `request_module()`.
- Integration role: card-side code registers a `snd_seq_device`; matching sequencer drivers bind later via bus matching on `id` and `argsize`, optionally through deferred module autoload.
- Risks/study notes: autoload is globally gated by `snd_seq_in_init`; matching is strict on both ID string and `argsize`, which is part of the ABI contract for a sequencer device type.

## `sources/bpf-next/sound/core/sound.c`
- Purpose: ALSA core character-device/minor registry for non-OSS device files, plus module autoload and top-level `/dev/snd/*` open path.
- Important symbols/configuration: module params `major` and `cards_limit`; globals `snd_major`, `snd_ecards_limit`; `snd_request_card()`, `snd_lookup_minor_data()`, `snd_register_device()`, `snd_unregister_device()`, `snd_open()`, `snd_find_free_minor()`.
- Dependencies: Linux char-device registration, ALSA card/info/control/minor infrastructure, optional module autoload for `snd-card-*`, `snd-seq`, and `snd-timer`.
- Integration role: central registry mapping minors to ALSA device types and private data, installing device nodes and replacing `file_operations` on open with the registered subsystem handler.
- Risks/study notes: `snd_lookup_minor_data()` takes a device reference on the associated card, so callers must unref later; autoload temporarily drops `sound_mutex` and rechecks state after module load; dynamic-minor and static-minor builds differ materially in allocation policy.

## `sources/bpf-next/sound/core/sound_kunit.c`
- Purpose: KUnit coverage for selected sound-core helpers, mostly PCM format metadata/silence handling and a few card/runtime utility functions.
- Important symbols: test tables `valid_fmt`, `p_avail_data`, `c_avail_data`; cases for `snd_pcm_format_*`, `snd_pcm_playback_avail()`, `snd_pcm_capture_avail()`, `snd_card_set_id()`, `snd_pcm_format_name()`, `snd_component_add()`.
- Dependencies: KUnit, `sound/core.h`, and `sound/pcm.h`.
- Integration role: regression tests for basic sound-core utility behavior rather than sequencer-specific logic.
- Risks/study notes: coverage is narrow and functional; it does not exercise concurrency, device registration, or sequencer paths from this subset; several tests validate invalid-format handling via synthetic out-of-range enum values.

## `sources/bpf-next/sound/core/sound_oss.c`
- Purpose: OSS compatibility minor registry layered on ALSA, including lookup, registration/unregistration, and `/proc` reporting for OSS-style device nodes.
- Important symbols: `snd_lookup_oss_minor_data()`, `snd_register_oss_device()`, `snd_unregister_oss_device()`, `snd_oss_kernel_minor()`, OSS minor arrays and alias handling (`audio`, `dmmidi`, etc.).
- Dependencies: ALSA core/minor structures, OSS sound registration helpers, procfs, and `linux/sound.h`.
- Integration role: maps ALSA card/device types onto OSS minor numbers and registers special OSS device nodes, sometimes with secondary alias minors for compatibility.
- Risks/study notes: registration can install a primary and secondary alias minor pointing to the same `snd_minor` record; unregister intentionally drops the mutex before `unregister_sound_special()` because that path may release cards and deadlock otherwise.
