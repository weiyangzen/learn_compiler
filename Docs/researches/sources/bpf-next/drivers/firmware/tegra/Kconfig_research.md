# Research: sources/bpf-next/drivers/firmware/tegra/Kconfig

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/Kconfig`
- Purpose: build-time gating for Tegra firmware transport pieces.
- Important symbols/configuration: `CONFIG_TEGRA_IVC` enables the Tegra inter-VM/inter-processor shared-memory protocol; `CONFIG_TEGRA_BPMP` enables the Boot and Power Management Processor driver, requires `ARCH_TEGRA`, `TEGRA_HSP_MBOX`, little-endian CPUs, and selects `TEGRA_IVC`.
- Dependencies/integration: this menu controls whether the Tegra BPMP IPC core and IVC transport objects from the local `Makefile` participate in the kernel build.
- Risks/study notes: `TEGRA_IVC` is directly user-visible only under `COMPILE_TEST`; `TEGRA_BPMP` is the top-level functional switch for the rest of the Tegra firmware subtree here.
