# Research: sources/bpf-next/drivers/hsi/controllers/Kconfig

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/Kconfig`
- Purpose: build-time gate for OMAP SSI controller support.
- Important configuration: `CONFIG_OMAP_SSI` is `tristate`, depends on `HSI`, `OF`, `COMMON_CLK`, and either `ARCH_OMAP3` or `COMPILE_TEST`.
- Integration role: enables the platform driver pair built in this directory and therefore the HSI controller/port stack used by `ssi_protocol`.
- Risks/study notes: no sub-options here; if `OF` or clock support is absent the driver is unavailable even for test builds except via `COMPILE_TEST`.
