# Research: sources/bpf-next/drivers/clk/samsung/Kconfig

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/samsung/Kconfig`
Purpose: Kconfig menu for Samsung clock-controller drivers.

- Important symbols/configuration: `COMMON_CLK_SAMSUNG` is the umbrella option; SoC-specific options select individual drivers; `EXYNOS_ACPM_CLK` enables the ACPM-firmware-controlled clock driver; `TESLA_FSD_COMMON_CLK` is gated behind both Samsung common clocks and ARM64 Exynos support.
- Dependencies: mostly `OF`, architecture symbols, and for ACPM clocks `EXYNOS_ACPM_PROTOCOL || (COMPILE_TEST && !EXYNOS_ACPM_PROTOCOL)`.
- Integration role: controls which Samsung clock objects in `drivers/clk/samsung/Makefile` are built.
- Risks: compile-test visibility can hide platform-only dependencies until runtime. The ACPM option intentionally allows compile testing without the protocol enabled, so build coverage is broader than runtime coverage.
- Study notes: the comment at the top is important context: newer Exynos platforms are expected to select `COMMON_CLK_SAMSUNG` rather than independent legacy options.
