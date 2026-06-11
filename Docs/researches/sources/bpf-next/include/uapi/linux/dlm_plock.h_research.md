# Research: sources/bpf-next/include/uapi/linux/dlm_plock.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dlm_plock.h`
Purpose: misc-device ABI for DLM POSIX lock coordination across nodes. Important symbols: device name/version macros, operation enum `DLM_PLOCK_OP_*`, close flag `DLM_PLOCK_FL_CLOSE`, and `struct dlm_plock_info`. Dependencies/integration: intended for lockd/userspace daemons that proxy POSIX record-lock state into clustered DLM coordination. Risks/study notes: the struct is a packed operation/result envelope with both input fields and returned `rv`; userspace must preserve versioning and signedness of `nodeid`/`rv`.
