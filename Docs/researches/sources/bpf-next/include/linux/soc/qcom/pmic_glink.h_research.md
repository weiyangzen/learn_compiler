# Research: sources/bpf-next/include/linux/soc/qcom/pmic_glink.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/pmic_glink.h`
- Purpose: client API for Qualcomm PMIC GLINK channels.
- Important symbols: owner IDs for battmgr/USB-C, message types `REQ_RESP` and `NOTIFY`, wire header `struct pmic_glink_hdr`, and client allocation/register/send APIs.
- Dependencies/integration: client creation is devres-managed and supports both message callbacks and PDR callbacks.
- Risks/study notes: no config stubs are provided, so consumers assume PMIC GLINK support is linked. Wire header fields are little-endian and fixed-width, making this an ABI boundary.
