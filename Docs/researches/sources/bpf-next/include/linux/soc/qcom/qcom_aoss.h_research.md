# Research: sources/bpf-next/include/linux/soc/qcom/qcom_aoss.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/qcom_aoss.h`
- Purpose: Qualcomm AOSS QMP messaging API.
- Important symbols: opaque `struct qmp`, `qmp_send()`, `qmp_get()`, `qmp_put()`, with `CONFIG_QCOM_AOSS_QMP` stubs.
- Dependencies/integration: device drivers acquire a QMP transport handle from a device and send formatted commands.
- Risks/study notes: `qmp_send()` is variadic, so format-string correctness is part of the API contract. Disabled builds return `-ENODEV`/`ERR_PTR`.
