# Research: sources/bpf-next/sound/core/seq/seq_clientmgr.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq_clientmgr.c`
- Purpose: main sequencer client manager handling user/kernel client lifecycles, event enqueue/delivery, subscriptions, queues, pools, and ioctls.
- Important symbols: client tables `clienttab[]`/`clienttablock[]`; lifecycle helpers `seq_create_client1`, `seq_free_client1`, `snd_seq_open/release`; event path `snd_seq_dispatch_event`, `snd_seq_deliver_event`, `snd_seq_kernel_client_enqueue/dispatch`; large ioctl handler table and per-command helpers.
- Dependencies/integration: central dependency hub for queues, timers, memory pools, ports, system notifications, optional UMP conversion, and compat wrappers.
- Risks: complex concurrency model mixes spinlocks, mutexes, rwsems, and custom use-lock refs; correctness depends on strict lock layering. Module auto-loading in `client_use_ptr()` can trigger side effects during lookup. Event delivery mutates packets in place and restores them, so packet-size assumptions must remain exact.
- Study notes: client types are `USER_CLIENT` vs `KERNEL_CLIENT`; direct events bypass queues, while `NOTE` events are expanded into immediate note-on plus re-enqueued note-off; UMP conversion can occur transparently unless `SNDRV_SEQ_FILTER_NO_CONVERT` is set.
