# Research: sources/bpf-next/include/linux/qed/roce_common.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qed/roce_common.h`
RoCE-specific firmware constants plus the asynchronous event enumeration used to classify QP/CQ/SRQ notifications and errors. The main study point is that `enum roce_async_events_type` ordering is effectively protocol ABI, so inserting/reordering values would be compatibility-sensitive.
