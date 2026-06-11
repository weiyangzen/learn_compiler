# Research: sources/bpf-next/drivers/hv/hv_snapshot.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_snapshot.c`
- Purpose: VSS/backup integration service that negotiates IC versions, accepts snapshot/freeze/thaw/hot-backup requests from the host, forwards actionable operations to userspace, and replies when complete.
- Key symbols/config: version constants `VSS_VERSION`, `vss_versions[]`, `fw_versions[]`; single serialized `vss_transaction`; `vss_timeout_work`, `vss_handle_request_work`; `vss_send_op()`, `vss_respond_to_host()`, `hv_vss_onchannelcallback()`.
- Dependencies/integration/risk/study notes: uses the same `hvutil_transport` model as KVP but with a longer `VSS_FREEZE_TIMEOUT`; suspend handling is notable because `hv_vss_pre_suspend()` fabricates a THAW to userspace and forcibly resets state, so transaction ordering around suspend/resume is the main risk surface.
