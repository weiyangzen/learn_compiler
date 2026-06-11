# Research: sources/bpf-next/drivers/soc/samsung/exynos5422-asv.h

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos5422-asv.h`
- Purpose/integration: Small public header for the Exynos5422 ASV backend; defines subsystem IDs (`ARM`, `KFC`) and exposes `exynos5422_asv_init()` to the common ASV code.
- Key details/risks: Build gating is via `CONFIG_EXYNOS_ASV_ARM`; when disabled, the inline stub returns `-ENOTSUPP`. Study note: this header is purely interface glue, so actual semantics live in `exynos-asv.h` and the `.c` implementation.
