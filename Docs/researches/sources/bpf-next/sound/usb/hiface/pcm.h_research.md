# Research: sources/bpf-next/sound/usb/hiface/pcm.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/hiface/pcm.h`
- Purpose: hiFace PCM public-private interface.
- Important symbols/configuration: exports `hiface_pcm_init()` and `hiface_pcm_abort()`.
- Dependencies/integration: used by hiFace probe/disconnect code.
- Risks/study notes: interface surface is intentionally narrow; stream ownership remains entirely in `pcm.c`.
