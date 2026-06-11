# Research: sources/bpf-next/drivers/firmware/smccc/Makefile

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/smccc/Makefile`
- Purpose: build wiring for generic SMCCC support.
- Important mapping: `smccc.o` and `kvm_guest.o` under discovery; `soc_id.o` when `ARM_SMCCC_SOC_ID` is enabled.
- Integration role: shows the split between base runtime, KVM-hypervisor discovery, and optional sysfs SoC registration.
