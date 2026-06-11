# Research: sources/bpf-next/drivers/interconnect/qcom/bcm-voter.h

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/bcm-voter.h`
- Purpose: public local header for BCM voter lookup/add/commit helpers.
- Important symbols/configuration: exports `of_bcm_voter_get()`, `qcom_icc_bcm_voter_add()`, and `qcom_icc_bcm_voter_commit()`.
- Dependencies/integration: includes command DB, RPMh, TCS, and local `icc-rpmh.h`, so it is specifically for RPMh-backed Qualcomm providers.
- Risks/study notes: no structure definitions are exposed here beyond forward usage; users depend on `icc-rpmh.h` for BCM/node types.
