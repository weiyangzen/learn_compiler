# Research: sources/bpf-next/sound/soc/pxa/pxa2xx-ac97.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/pxa/pxa2xx-ac97.c`
Purpose: PXA2xx AC97 transport driver wrapping the platform AC97 controller and mapping PCM/AUX/MIC FIFOs into ASoC DAIs. Important symbols: AC97 controller ops proxy to `pxa2xx_ac97_*` helpers, startup hooks attach the correct DMA descriptors per stream, and three DAI drivers model hifi stereo, aux mono, and mic mono. Dependencies: AC97 controller/core APIs, PXA DMAengine PCM support, platform data helpers in `asoc-pxa.h`, and `pxa2xx_ac97_hw_*` low-level routines. Integration role: single physical AC97 interface driver registered as `"pxa2xx-ac97"` and exposing multiple logical DAIs. Risks/study notes: the module assumes exactly one AC97 port (`pdev->id == -1`), and startup-time DMA binding depends on resource addresses discovered at probe.
