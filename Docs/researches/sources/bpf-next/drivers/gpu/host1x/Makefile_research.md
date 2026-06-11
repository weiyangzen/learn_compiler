# Research: sources/bpf-next/drivers/gpu/host1x/Makefile

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/host1x/Makefile`
- Purpose: build composition for host1x core and optional context support.
- Important symbols/config: always builds bus/syncpt/dev/intr/cdma/channel/job/debug/mipi/fence and multiple hardware backends; adds `context.o` if `CONFIG_IOMMU_API`; builds `context_bus.o` for `CONFIG_TEGRA_HOST1X_CONTEXT_BUS`.
- Dependencies: SoC-specific host1x hardware generation files under `hw/`.
- Integration role: assembles the host1x infrastructure module(s).
- Risks: hardware support is split per host1x generation; missing config may omit context management features.
- Study notes: `host1x.o` is the main core object, while `context_bus.o` is a separate object keyed by the hidden context-bus config.
