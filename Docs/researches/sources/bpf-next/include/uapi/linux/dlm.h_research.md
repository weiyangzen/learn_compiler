# Research: sources/bpf-next/include/uapi/linux/dlm.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dlm.h`
Purpose: core userspace lock-manager ABI types for DLM lockspaces and lock status blocks. Important symbols: opaque `dlm_lockspace_t`, `struct dlm_lksb`, status flags `DLM_SBF_*`, and lockspace creation flags `DLM_LSFL_*`. Dependencies/integration: pulls in `linux/dlmconstants.h` for modes/flags and supplies the shared status structure used by higher-level device/library APIs. Risks/study notes: `sb_lksb` fields are dual-purpose in/out state, especially `sb_lkid` and `sb_lvbptr`; comments define semantic return codes and deprecation for `DLM_LSFL_TIMEWARN`.
