# Research: sources/bpf-next/drivers/firmware/tegra/Makefile

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/Makefile`
- Purpose: object composition for Tegra firmware drivers.
- Important symbols/configuration: `tegra-bpmp-y = bpmp.o`; SoC backends are selected per `CONFIG_ARCH_TEGRA_*`, with `bpmp-tegra186.o` reused for Tegra186/194/234/264 and `bpmp-tegra210.o` for Tegra210; `bpmp-debugfs.o` is optional under `CONFIG_DEBUG_FS`; `ivc.o` is built when `CONFIG_TEGRA_IVC` is enabled.
- Dependencies/integration: directly mirrors the Kconfig split between the generic BPMP core, SoC-specific transport backends, optional debugfs exposure, and standalone IVC transport code.
- Risks/study notes: the 186 backend is intentionally the shared implementation for multiple later SoCs, so SoC-specific differences must be encoded in data tables rather than source selection.
