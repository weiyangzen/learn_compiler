# Research: sources/bpf-next/include/uapi/linux/cn_proc.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cn_proc.h`
Purpose: connector payload ABI for process lifecycle and credential events. Important symbols: `enum proc_cn_mcast_op`, `enum proc_cn_event`, `PROC_EVENT_ALL`, `struct proc_input`, `struct proc_event`, and inline mask helper `valid_event()`. Dependencies/integration: builds on the connector subsystem and `linux/types.h`; intended to be embedded in connector messages routed via `connector.h`. Risks/study notes: event filtering is bitmap-based and `PROC_EVENT_ALL` must track enum additions; `struct proc_event` uses a tagged union and mixed pid/tgid naming, so consumers must honor `what` before decoding `event_data`.
