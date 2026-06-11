# Research: sources/bpf-next/drivers/firmware/smccc/smccc.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/smccc/smccc.c`
- Purpose: generic SMCCC runtime state: negotiated version/conduit, TRNG availability, SOC_ID discovery, hypervisor UUID checks, and child device creation.
- Important symbols: globals `smccc_version`, `smccc_conduit`, `smccc_trng_available`, `smccc_soc_id_version/revision`; `arm_smccc_version_init()`, `arm_smccc_1_1_get_conduit()`, `arm_smccc_get_version()`, `arm_smccc_hypervisor_has_uuid()`.
- Dependencies/integration: initialized from PSCI (`psci_init_smccc()` in this subset); uses architecture TRNG probe and optionally registers a `smccc_trng` platform device.
- Behavior: once SMCCC version/conduit are known, probes TRNG and `ARCH_SOC_ID` support for SMCCC >= 1.2, caching results for later consumers.
- Risks: global singleton state assumes one system-wide SMCCC context; `arm_smccc_hypervisor_has_uuid()` depends on working 1.1-style invoke support.
- Study notes: this file is small but central because PSCI and SOC_ID code depend on the cached version/conduit.
