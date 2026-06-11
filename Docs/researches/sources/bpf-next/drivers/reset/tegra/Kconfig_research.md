# Research: sources/bpf-next/drivers/reset/tegra/Kconfig

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/tegra/Kconfig`
- Purpose: Kconfig toggle for Tegra BPMP reset support.
- Key symbols/config: `RESET_TEGRA_BPMP` defaults to `TEGRA_BPMP` and is visible for `COMPILE_TEST`.
- Dependencies/integration: reset controller is part of BPMP support rather than a standalone platform device.
- Risks/study notes: `bool` scope means built-in only.
