# Research: sources/bpf-next/drivers/clk/zynqmp/Kconfig

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clk/zynqmp/Kconfig`
- Purpose/integration: introduces `COMMON_CLK_ZYNQMP`, the Kconfig switch for ZynqMP UltraScale+ clock-controller support, with `ZYNQMP_FIRMWARE || COMPILE_TEST` dependency and default enable when firmware support exists.
- Key points/risks/study notes: the help text makes PMU firmware a runtime dependency. In this subset, study it together with the local `Makefile`, because the visible build gate there uses `CONFIG_ARCH_ZYNQMP`, not `CONFIG_COMMON_CLK_ZYNQMP`.
