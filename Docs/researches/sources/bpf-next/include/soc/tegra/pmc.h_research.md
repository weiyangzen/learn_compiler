# Research: sources/bpf-next/include/soc/tegra/pmc.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/pmc.h`
This is the public power-management-controller interface for CPU power, powergates, I/O pads, and suspend-mode coordination. Important symbols are CPU power helpers, the legacy `TEGRA_POWERGATE_*` IDs, the large `enum tegra_io_pad`, the device-based PMC APIs (`devm_tegra_pmc_get()`, `tegra_pmc_powergate_*()`, `tegra_pmc_io_pad_power_*()`), legacy non-device wrappers, and suspend-mode setters/getters tied to `pm.h`. It integrates with device drivers, domain/power sequencing, and system suspend logic; many consumers will use this instead of talking to raw PMC registers. Risks/study notes: there is a mix of modern device-scoped APIs and legacy global APIs, many functions can stub to `-ENOSYS`, and the powergate ID namespace is old SoC-oriented numeric ABI that callers must not reinterpret casually.
