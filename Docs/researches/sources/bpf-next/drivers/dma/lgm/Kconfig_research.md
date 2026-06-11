# Research: sources/bpf-next/drivers/dma/lgm/Kconfig

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/lgm/Kconfig`
- Purpose: build-time enablement for Intel Lightning Mountain centralized DMA support.
- Important symbols/configuration: `CONFIG_INTEL_LDMA`; depends on `X86 || COMPILE_TEST`; selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.
- Dependencies/integration/risk/study notes: integrates the LGM driver into Kconfig only; study note is that this is a pure feature gate with no runtime logic.
