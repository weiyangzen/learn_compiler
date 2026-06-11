# Research: sources/bpf-next/sound/soc/sof/compress.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/compress.c`
- Purpose: SOF compressed-stream ALSA ops and bookkeeping.
- Important symbols: `sof_compressed_ops`, `snd_sof_compr_fragment_elapsed()`, `sof_compr_{open,free,set_params,trigger,copy,pointer}`.
- Dependencies: SOF IPC messaging, firmware ABI version check, page-table creation, ALSA compress runtime/workqueue helpers.
- Integration role: allocates DMA pages, sends `SOF_IPC_STREAM_PCM_PARAMS`, tracks copied bytes using reported host position, and schedules fragment-elapsed callbacks outside IRQ context.
- Risks/study notes: requires FW ABI `>= 3.22.0`; frame format is hard-coded to `S32_LE`; copy paths clamp `count` to ring size and rely on wraparound arithmetic.
