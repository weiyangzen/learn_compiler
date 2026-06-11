# Research: sources/bpf-next/sound/core/seq/seq_lock.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq_lock.c`
- Purpose: helper for waiting until custom sequencer use-lock counters drain.
- Important symbols: exported `snd_use_lock_sync_helper()`.
- Dependencies/integration: used by FIFO/client/synth/MIDI teardown paths that need to wait for outstanding users of `snd_use_lock_t`.
- Risks: busy-waits via `schedule_timeout_uninterruptible(1)` and only warns after `5 * HZ`; a leaked reference can stall teardown indefinitely.
- Study notes: negative counters are treated as corruption and only logged.
