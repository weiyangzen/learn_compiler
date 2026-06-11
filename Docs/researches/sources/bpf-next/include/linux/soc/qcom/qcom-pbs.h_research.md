# Research: sources/bpf-next/include/linux/soc/qcom/qcom-pbs.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/qcom-pbs.h`
- Purpose: client API for Qualcomm PBS event triggering.
- Important symbols: opaque `struct pbs_dev`, `qcom_pbs_trigger_event()`, and `get_pbs_client_device()`, with `CONFIG_QCOM_PBS` stubs.
- Dependencies/integration: clients obtain a PBS handle from their device, then trigger bitmap-coded events.
- Risks/study notes: bitmap semantics are not documented here; callers need external knowledge of event mapping.
