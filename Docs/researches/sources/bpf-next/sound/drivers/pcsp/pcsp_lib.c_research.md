# Research: sources/bpf-next/sound/drivers/pcsp/pcsp_lib.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/pcsp/pcsp_lib.c`
Purpose: PCM playback engine for the PC speaker, using hrtimer callbacks and PIT programming to approximate sampled audio.

Key symbols/config: module param `nforce_wa`; timer path `pcsp_timer_update()`, `pcsp_pointer_update()`, `pcsp_do_timer()`; playback lifecycle `snd_pcsp_playback_{open,prepare,trigger,pointer,close}`; workqueue callback `pcsp_call_pcm_elapsed()` defers `snd_pcm_period_elapsed()` out of timing-sensitive context.

Dependencies: ALSA PCM APIs, hrtimers, PIT/i8253 port programming, workqueues, global `pcsp_chip`.

Integration role: provides the optional PCM half of the PC speaker driver, exposing a mono playback-only device with managed DMA buffer and fixed-rate characteristics.

Risks/study notes: mono-only and timing-sensitive by design; global singleton/workqueue state means concurrent instances are not a goal; sample output quality depends on hrtimer precision and platform quirks, with an explicit `nforce_wa` degraded-sound workaround.
