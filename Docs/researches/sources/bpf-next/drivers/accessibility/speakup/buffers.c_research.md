# Research: sources/bpf-next/drivers/accessibility/speakup/buffers.c

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/buffers.c`
- Implements Speakup’s internal ring buffer for synthesized output, using a fixed `u16` queue of 8192 entries.
- Key symbols are `synth_buffer_add/getc/peek/clear`, `synth_buffer_empty`, and TTY flow-control helpers `speakup_start_ttys()` / `speakup_stop_ttys()`. The buffer stores UTF-16-ish `u16` units, and `synth_buffer_skip_nonlatin1()` advances past non-Latin-1 data for synths that cannot emit it.
- Integration depends on global state from `speakup.h`/`spk_priv.h` such as `synth`, `spk_paused`, `synth_start()`, and console/TTY tables. Main risks are no explicit local locking in this file, silent drops when the synth is dead or the buffer is full, and blunt TTY throttling across all consoles.
