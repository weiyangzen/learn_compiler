# Research: sources/bpf-next/sound/core/pcm_local.h

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_local.h`
- Purpose: private header wiring together internal PCM core helpers shared across implementation units.
- Important symbols: extern `snd_pcm_known_rates`; prototypes for interval math, appl_ptr update, hw/state update, XRUN, silence fill, group init, sync-stop, and timer hooks.
- Inline helpers: `snd_pcm_avail()` / `snd_pcm_hw_avail()` dispatch to playback vs capture availability functions; `snd_pcm_dma_buffer_sync()` only performs explicit sync when `SNDRV_PCM_INFO_EXPLICIT_SYNC` is set.
- Configuration hooks: timer APIs are compiled to real functions under `CONFIG_SND_PCM_TIMER`, otherwise empty stubs; `PCM_RUNTIME_CHECK` centralizes runtime null checking.
- Iteration helper: `for_each_pcm_substream` abstracts traversal across playback/capture substream lists.
- Integration role: the header is the narrow internal contract between `pcm_lib.c`, `pcm_native.c`, `pcm_memory.c`, `pcm_timer.c`, and `pcm_misc.c`.
- Risks/study notes: this file exposes which cross-file dependencies are considered internal-only; anything declared here is likely part of the PCM core’s implementation boundary rather than public ALSA API.
