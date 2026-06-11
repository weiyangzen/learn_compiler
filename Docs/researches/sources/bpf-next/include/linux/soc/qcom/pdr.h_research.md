# Research: sources/bpf-next/include/linux/soc/qcom/pdr.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/pdr.h`
- Purpose: Process Domain Restart helper API layered on QMI service-registry notifications.
- Important symbols: service-name/path length limits, opaque `pdr_handle`/`pdr_service`, service-state enum, and APIs for allocating a handle, adding lookups, restarting a PD, and releasing the handle.
- Dependencies/integration: includes `qcom/qmi.h`; callback-based state notifications deliver `state` and `service_path` to clients.
- Risks/study notes: service-state values are magic constants, not small enums, so equality checks need exact values. No config guards here, so this is a hard dependency for users.
