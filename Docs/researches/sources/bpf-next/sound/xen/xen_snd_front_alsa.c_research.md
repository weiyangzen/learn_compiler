# Research: sources/bpf-next/sound/xen/xen_snd_front_alsa.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/xen/xen_snd_front_alsa.c`
- Purpose: ALSA-facing implementation for the Xen sound frontend, including PCM open/prepare/trigger/copy, backend capability refinement, shared-buffer management, and virtual card creation.
- Important symbols/configuration: stream/card info structs; format conversion table `ALSA_SNDIF_FORMATS`; `alsa_hw_rule()`, `alsa_open/close/hw_params/hw_free/prepare/trigger/pointer`, `xen_snd_front_alsa_handle_cur_pos()`, `new_pcm_instance()`, `xen_snd_front_alsa_init/fini()`.
- Dependencies: ALSA PCM core, Xen shared page-directory buffers, frontend RPC APIs, parsed XenStore config, event-channel pairs.
- Integration role: each ALSA substream maps to one Xen event-channel pair and one shared buffer. Runtime hw constraints are refined dynamically by querying the backend. Data movement is explicit through `.copy`/`.fill_silence`; mmap is intentionally unsupported.
- Risks: `xen_snd_front_alsa_handle_cur_pos()` triggers `snd_pcm_period_elapsed()` only when `out_frames > period_size`, not `>=`, which may delay exact-boundary notifications. `stream_free()` is called on every `hw_params`, so repeated setup/teardown relies on backend close succeeding or at least being harmless. Copy path is synchronous with backend writes/reads and may be latency-sensitive.
- Study notes: this driver deliberately clears MMAP-related capability bits in `alsa_open()` despite default hw templates potentially containing them.
