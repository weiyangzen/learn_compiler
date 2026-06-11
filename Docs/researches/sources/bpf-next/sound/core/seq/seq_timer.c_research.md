# Research: sources/bpf-next/sound/core/seq/seq_timer.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_timer.c`
- Purpose: ALSA-backed sequencer timer implementation handling tempo/PPQ/skew, current tick/real time, timer open/close/start/stop/continue, and interrupt-driven queue dispatch.
- Important symbols: `snd_seq_timer_new()/delete()`, `snd_seq_timer_defaults()`, `snd_seq_timer_set_tempo[_ppq]()`, `snd_seq_timer_set_position_*()`, `snd_seq_timer_set_skew()`, `snd_seq_timer_open()/close()`, `snd_seq_timer_start()/stop()/continue()`, `snd_seq_timer_get_cur_*()`.
- Dependencies: ALSA timer core, queue code (`snd_seq_check_queue()`), proc info, and default timer-selector globals declared in the header.
- Integration role: each sequencer queue owns one `snd_seq_timer`; the timer callback advances real/tick time and then drains ready events from the queue.
- Risks/study notes: only skew base `0x10000` is accepted; changing PPQ on a running timer is explicitly rejected; timer open falls back to the global system timer if the requested timer cannot be opened.
