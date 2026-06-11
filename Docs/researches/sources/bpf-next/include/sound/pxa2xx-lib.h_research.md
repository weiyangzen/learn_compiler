# Research: sources/bpf-next/include/sound/pxa2xx-lib.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/pxa2xx-lib.h`
- Exported helper prototypes for PXA2xx PCM and AC97 implementations.
- Important symbols: PCM ops (`pxa2xx_pcm_*`, `pxa2xx_soc_pcm_*`) and AC97 reset/read/write/hw probe helpers.
- Dependencies: platform device, PCM, ASoC component/runtime types.
- Integration role: shared library surface for PXA machine drivers/components.
- Risks/study notes: header is prototype-only; important split is legacy PCM API vs newer ASoC component-oriented wrappers.
