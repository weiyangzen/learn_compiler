# Research: sources/bpf-next/drivers/firmware/smccc/soc_id.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/smccc/soc_id.c`
- Purpose: registers a `soc_bus` device describing firmware-reported SoC ID and revision via SMCCC `ARCH_SOC_ID`.
- Important symbols: JEP106 parsing macros, ARM64 helper `smccc_soc_name_init()` fetching optional name string from SMCCC 1.6-style extended response, module init/exit `smccc_soc_init()/smccc_soc_exit()`.
- Dependencies/integration: consumes cached values from `smccc.c`, registers `struct soc_device`, and formats family/soc_id/revision strings for sysfs.
- Behavior: only runs when SMCCC >= 1.2 and `ARCH_SOC_ID` is implemented; on ARM64 it also tries to fetch a human-readable SoC name across registers `a1..a17`.
- Risks: name parsing depends on correct NUL termination/padding from firmware; invalid version/revision returns abort init. Static string buffers are fixed-size and formatted once at init.
- Study notes: useful as a consumer example of the generic SMCCC discovery state established earlier by PSCI/SMCCC init.
