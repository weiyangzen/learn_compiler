# Research: sources/bpf-next/sound/usb/endpoint.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/endpoint.c`
- Purpose: transport engine for USB audio endpoints: URB allocation, packet sizing, callback dispatch, endpoint open/prepare/start/stop lifecycle, sync-feedback handling, and interface/clock refcounting.
- Important symbols/configuration: local endpoint states `EP_STATE_*`; refcount helpers `snd_usb_iface_ref`/`snd_usb_clock_ref`; packet-size logic in `synced_next_packet_size()`, `next_packet_size()`, `snd_usb_endpoint_next_packet_size()`; playback queueing via `snd_usb_queue_pending_output_urbs()`; URB completion in `snd_complete_urb()`; configuration in `data_ep_set_params()`, `sync_ep_set_params()`, `snd_usb_endpoint_set_params()`, `snd_usb_endpoint_prepare()`.
- Dependencies/integration: depends on `card.h` shared structs, `clock.h` for clock/sample-rate programming, `pcm.h` callback contracts, `helper.h` for interface lookup, and `quirks.h`; this is the execution layer used by PCM/substream code after format and clock selection.
- Risks/study notes: heavy concurrency surface across atomics, spinlocks, async URB completion, and mutex-protected setup; packet sizing mixes frames/bytes and implicit-feedback FIFO state; stop/release paths must avoid races with in-flight callbacks and shutdown/unlink handling.
