# Research: sources/bpf-next/drivers/firmware/smccc/Kconfig

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/smccc/Kconfig`
- Purpose: Kconfig controls for generic Arm SMCCC support, discovery, and optional SOC_ID sysfs exposure.
- Important options: `HAVE_ARM_SMCCC`, `HAVE_ARM_SMCCC_DISCOVERY`, `ARM_SMCCC_SOC_ID`.
- Dependencies: discovery depends on `ARM_PSCI_FW`; SOC_ID selects `SOC_BUS`.
- Integration role: these settings gate the generic SMCCC runtime in `smccc.c`, KVM hypervisor feature discovery, and SoC identification via firmware.
