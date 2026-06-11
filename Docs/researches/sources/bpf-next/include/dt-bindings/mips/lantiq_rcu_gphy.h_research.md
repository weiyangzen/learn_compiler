# Research: sources/bpf-next/include/dt-bindings/mips/lantiq_rcu_gphy.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mips/lantiq_rcu_gphy.h`
Purpose: mode selectors for Lantiq RCU-controlled GPHYs. Important symbols: `GPHY_MODE_GE` and `GPHY_MODE_FE`. Dependencies/integration: used by DT to choose gigabit vs fast-ethernet PHY operating mode. Risks/study notes: minimal header; semantic correctness depends entirely on the attached PHY/IP capabilities.
