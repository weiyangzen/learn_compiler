# Research: sources/bpf-next/drivers/amba/Kconfig

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/amba/Kconfig`
Purpose: Kconfig entry points for the AMBA core and the Tegra AHB helper.

Important symbols/configuration: `ARM_AMBA` is a bool umbrella. `TEGRA_AHB` depends on `ARM_AMBA`, defaults to `y` on `ARCH_TEGRA`, and is exposed for `COMPILE_TEST`.

Dependencies: Standard Kconfig relationships; `TEGRA_AHB` cannot exist without the AMBA core being enabled.

Integration role: Controls whether `drivers/amba/bus.c` and `tegra-ahb.c` are built.

Risks: Minimal; the main practical detail is that Tegra AHB is default-on only for Tegra architectures.

Study notes: `ARM_AMBA` has no prompt, so it is a hidden internal switch selected elsewhere.
