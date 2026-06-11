# Research: sources/bpf-next/sound/soc/intel/avs/pcm.h

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/pcm.h`
- Purpose: minimal header exposing only `avs_period_elapsed()`.
- Important symbols: `avs_period_elapsed(struct snd_pcm_substream *substream)`.
- Dependencies: ALSA PCM types.
- Integration role: lets other AVS code signal period completion into the PCM component.
- Risks/study notes: intentionally tiny; most PCM implementation details stay private to `pcm.c`.
