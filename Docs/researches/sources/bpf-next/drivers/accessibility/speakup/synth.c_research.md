# Research: sources/bpf-next/drivers/accessibility/speakup/synth.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/synth.c`
- Purpose: runtime core for Speakup synthesizers. It owns synth registration, active synth selection, buffering/flush behavior, timer-triggered wakeups, UTF-8 ingestion, and default synth variable setup.
- Important symbols: global `synth`, `speakup_info`, `synth_time_vars[]`, `_spk_do_catch_up()`, `synth_init()/synth_add()/synth_remove()/synth_release()`, `synth_write()/synth_writeu()/synth_printf()`, and indexing helpers like `synth_insert_next_index()`.
- Dependencies/integration: depends on synth-buffer helpers, `speakup_event`, `speakup_task`, variable registration from `varhandlers.c`, sysfs attribute groups from each synth, and `spk_mutex`/`speakup_info.spinlock` for lifecycle and buffer coordination.
- Risks/study notes: concurrency is central here: synth lifetime is mutex-protected while buffer/catch-up flow is spinlock-protected. The UTF-8 path is permissive and BMP-only (`value < 0x10000`), with minimal validation. `do_synth_init()` both probes hardware and mutates global variable defaults, so synth switching is stateful rather than purely pluggable.
