# Research: sources/bpf-next/sound/soc/apple/Kconfig

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/apple/Kconfig`
Purpose: single config entry for the Apple MCA driver. `CONFIG_SND_SOC_APPLE_MCA` depends on `ARCH_APPLE || COMPILE_TEST` and selects `SND_DMAENGINE_PCM`; integration-wise this is just the feature gate. Study note: runtime dependencies such as OF clocks, DMA, reset, and PM domains are enforced in code/DT, not here.
