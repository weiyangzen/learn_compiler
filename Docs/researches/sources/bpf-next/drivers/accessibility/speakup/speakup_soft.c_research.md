# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_soft.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_soft.c`
- Purpose: exposes Speakup output to userspace software synthesizers via `/dev/softsynth` and `/dev/softsynthu`.
- Important symbols/config: `synth_soft`; misc devices `synth_device`/`synthu_device`; read path `softsynthx_read` with ASCII vs UTF-8 modes; write path stores returned index in `last_index`; `softsynth_adjust` maps core `PUNC_LEVEL` changes onto synth-local `PUNCT`.
- Dependencies: miscdevice and poll APIs, shared speech buffer and wait queue `speakup_event`, generic var/sysfs layer.
- Integration role: bridge from kernel screen-review logic to userland TTS daemons; unlike hardware synths, it has no transport ops and treats userspace readers as the synth consumer.
- Risks: global `init_pos` and `last_index` make state process-shared; opening the device flips `alive` and excludes concurrent readers; read path intermixes init-string emission with buffered speech and flush byte `0x18`.
- Study notes: `/dev/softsynthu` emits UTF-8 encoded `u16` characters, while `/dev/softsynth` strips non-Latin-1 via `synth_buffer_skip_nonlatin1()`.
