# Research: sources/bpf-next/drivers/interconnect/qcom/Kconfig

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/Kconfig`
- Purpose: very large Kconfig surface for Qualcomm interconnect families: legacy SMD RPM, RPMh/BCM-voter based QNoC, and OSM L3.
- Important symbols/configuration: `INTERCONNECT_QCOM` is the umbrella; `INTERCONNECT_QCOM_RPMH_POSSIBLE` encodes “RPMh or COMPILE_TEST” logic and is reused by many modern SoCs; most modern SoC entries `select INTERCONNECT_QCOM_RPMH` and `INTERCONNECT_QCOM_BCM_VOTER`, while older ones select `INTERCONNECT_QCOM_SMD_RPM`.
- Dependencies/integration: drives build selection for the `Makefile` objects and implicitly partitions the codebase into SMD RPM vs RPMh backends.
- Risks/study notes: there are many SoC-specific symbols; studying dependency chains is important because some drivers are modules only when deep RPMh prerequisites permit it.
