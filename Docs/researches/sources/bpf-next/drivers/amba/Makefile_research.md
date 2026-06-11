# Research: sources/bpf-next/drivers/amba/Makefile

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/amba/Makefile`
Purpose: Build rules for the AMBA core and Tegra AHB driver.

Important symbols/configuration: `bus.o` is gated by `CONFIG_ARM_AMBA`; `tegra-ahb.o` is gated by `CONFIG_TEGRA_AHB`.

Dependencies: Direct reflection of the Kconfig switches above.

Integration role: Confirms that Tegra AHB is a separate driver layered on top of the AMBA area, not part of the bus core object.

Risks: None in logic.

Study notes: Useful when tracing symbol origins such as `amba_bustype` versus Tegra-specific exported functions.
