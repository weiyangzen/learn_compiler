# Research: sources/bpf-next/drivers/media/rc/rc-ir-raw.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/rc-ir-raw.c`
- Purpose: core raw IR event engine for enqueueing pulse/space samples, scheduling decode work, handling edge-derived timing, and providing generic raw encoders.
- Important symbols: global `ir_raw_handler_lock`, `ir_raw_client_list`, `ir_raw_handler_list`, `available_protocols`, and the worker thread `ir_raw_event_thread()`.
- Receive flow: drivers call `ir_raw_event_store*()` variants; events are pushed into `raw->kfifo`; `ir_raw_event_handle()` wakes a per-device kthread that runs registered decoders and forwards samples to `lirc_raw_event()`.
- Edge/timer handling: `ir_raw_event_store_edge()` converts transitions into durations; `ir_raw_event_store_with_timeout()` updates `last_event` and arms `edge_handle`; `ir_raw_edge_handle()` either synthesizes a timeout event or re-arms until the device timeout elapses.
- Encoding support: `ir_raw_gen_manchester()`, `ir_raw_gen_pd()`, `ir_raw_gen_pl()`, `ir_raw_encode_scancode()`, and `ir_raw_encode_carrier()` provide reusable protocol-encoder plumbing through registered handlers.
- Integration role: `ir_raw_event_prepare/register/unregister/free()` are called from `rc-main.c`; protocol modules register through `ir_raw_handler_register()`.
- Risks: `ir_raw_event_unregister()` comments that `raw` should be null-on-unlock for BPF callers, but this function does not null `dev->raw`; lifecycle safety depends on later teardown. Decoder dispatch holds `ir_raw_handler_lock` while calling handlers, so slow/buggy decoders can block the raw thread.
- Study notes: map the three storage entry points (`store`, `store_with_timeout`, `store_with_filter`) to hardware styles: duration-reporting, edge-reporting, and low-buffer devices.
