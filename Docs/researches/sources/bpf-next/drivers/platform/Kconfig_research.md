# Research: sources/bpf-next/drivers/platform/Kconfig

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/Kconfig`
Top-level platform-driver Kconfig aggregator: it only `source`s architecture/vendor submenus (`mips`, `loongarch`, `goldfish`, `chrome`, `surface`, `arm64`, etc.). Its role is build integration, not runtime behavior. Study note: the subset here shows `drivers/platform/arm64` and `drivers/platform/chrome` are enabled only through this fan-out.
