# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Kconfig

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/Kconfig`
- Purpose: kernel config entry point for Marvell RVU/OcteonTX2 AF, PF, VF, and e-switch drivers.
- Important configuration: `OCTEONTX2_AF` selects mailbox and devlink support and gates most of the subsystem; `NDC_DIS_DYNAMIC_CACHING` is an AF-only tuning/debug option; `OCTEONTX2_PF` pulls in `PAGE_POOL`, `DIMLIB`, optional `CRYPTO_LIB_AES`; `OCTEONTX2_VF` depends on PF being enabled; `RVU_ESWITCH` depends on PF and defaults to module.
- Dependencies/integration/risk: build enablement is architecture- and PCI-gated, with `PTP_1588_CLOCK_OPTIONAL` dependency on AF/PF. Study note: VF support is intentionally subordinate to PF/AF, matching the mailbox/resource-manager architecture visible in the AF sources.
