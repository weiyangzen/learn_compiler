# Research: sources/bpf-next/drivers/accessibility/speakup/thread.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/thread.c`
- Purpose: Speakup worker thread loop. It waits for queued speech or pending tones, invokes synth catch-up, and restarts stopped TTYs.
- Important symbols: exported waitqueue `speakup_event`, `speakup_thread()`, local `our_sound`, and the combined wake condition over `kthread_should_stop()`, pending bleep state, synth liveness, flush state, and synth-buffer emptiness.
- Dependencies/integration: consumes `speakup_info.spinlock`, global `spk_unprocessed_sound`, active `synth`, synth-buffer helpers, and `speakup_start_ttys()`.
- Risks/study notes: the thread intentionally drops `spk_mutex` around `schedule()` and lets synth callbacks take the spinlock themselves. This file is small but is the scheduler boundary for Speakup, so understanding its wake predicates helps explain latency and flush behavior.
