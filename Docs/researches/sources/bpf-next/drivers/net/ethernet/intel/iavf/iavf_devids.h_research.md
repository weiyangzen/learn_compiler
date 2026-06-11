# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_devids.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_devids.h`
- Purpose: PCI device ID definitions for the VF driver.
- Important symbols: `IAVF_DEV_ID_VF`, `IAVF_DEV_ID_VF_HV`, `IAVF_DEV_ID_ADAPTIVE_VF`, `IAVF_DEV_ID_X722_VF`.
- Dependencies/config: none beyond standard inclusion; these IDs are typically consumed by PCI ID tables elsewhere.
- Integration role: minimal but ABI-relevant hardware binding layer, determining which virtual-function devices the driver can match.
- Risks: any change here directly affects probe/bind behavior.
- Study notes: small file; keep it in mind when mapping feature differences across virtual hardware generations.
