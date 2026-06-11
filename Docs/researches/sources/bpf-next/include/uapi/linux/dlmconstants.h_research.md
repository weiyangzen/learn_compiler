# Research: sources/bpf-next/include/uapi/linux/dlmconstants.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dlmconstants.h`
Purpose: shared constant definitions for DLM lockspaces, resource-name limits, lock modes, request flags, and extra return codes. Important symbols: `DLM_LOCKSPACE_LEN`, `DLM_RESNAME_MAXLEN`, lock modes `DLM_LOCK_*`, request flags `DLM_LKF_*`, and special codes `DLM_ECANCEL`, `DLM_EUNLOCK`. Dependencies/integration: foundational header used by both `dlm.h` and device-facing DLM code. Risks/study notes: comments are effectively part of the ABI contract because many flags have subtle queueing/deadlock/LVB semantics; `DLM_LKF_TIMEOUT` is explicitly deprecated/reserved and should not be repurposed by userspace.
