# Research: sources/bpf-next/drivers/soc/lantiq/fpi-bus.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/lantiq/fpi-bus.c`
- Purpose: DT platform driver that configures Lantiq XRX200 FPI/RCU bus settings, disables FPI burst, and populates child devices.
- Important symbols/config: `ltq_fpi_probe()`, `XBAR_ALWAYS_LAST`, `XBAR_FPI_BURST_EN`, `RCU_VR9_BE_AHB1S`, required property `lantiq,offset-endianness`.
- Dependencies/integration: MMIO resource 0 for XBAR, optional phandle lookup named `lantiq,rcu` via syscon/regmap, and DT child population.
- Risks/study notes: comment says RCU configuration is optional, but the current code treats phandle lookup failure as fatal. The function sets AHB endianness before disabling burst and creating child devices.
