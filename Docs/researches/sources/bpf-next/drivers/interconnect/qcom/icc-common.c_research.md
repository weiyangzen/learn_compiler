# Research: sources/bpf-next/drivers/interconnect/qcom/icc-common.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-common.c`
- Purpose: small Qualcomm helper translating extended OF ICC specifiers into `{ node, tag }`.
- Important symbols/configuration: `qcom_icc_xlate_extended()` calls generic `of_icc_xlate_onecell()`, allocates `struct icc_node_data`, copies the node pointer, and interprets a second DT argument as `tag`; extra arguments only trigger a warning.
- Dependencies/integration: used by Qualcomm providers that need per-path bucket tags, and fits into the core’s `provider->xlate_extended` hook.
- Risks/study notes: only up to two arguments are meaningful here; any richer DT encoding would need a different translator.
