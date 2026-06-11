# Research: sources/bpf-next/include/dt-bindings/mailbox/qcom-ipcc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/mailbox/qcom-ipcc.h`
Purpose: Qualcomm IPCC binding IDs. Important symbols are MPROC signal IDs (`GLINK_QMP`, `TZ`, `SMP2P`, `PING`) and client IDs (`AOP`, `TZ`, `MPSS`, `LPASS`, `APSS`, `GPU`, `PCIE*`, `GPDSP*`, etc.). No includes. Risks/study notes: client numbering has intentional holes, so tables must not assume dense IDs.
