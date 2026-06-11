# Research: sources/bpf-next/drivers/input/rmi4/Makefile

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/Makefile`
- Purpose: compilation map for the RMI4 subsystem.
- Important symbols/config: `rmi_core-y` base objects, conditional function objects keyed to `CONFIG_RMI4_*`, and transport modules `rmi_i2c.o`, `rmi_spi.o`, `rmi_smbus.o`.
- Dependencies/integration/risk: directly mirrors `Kconfig`; the main study value is understanding which function handlers are always in `rmi_core` versus built conditionally, especially for tracing what `rmi_bus.c` expects to register at runtime.
