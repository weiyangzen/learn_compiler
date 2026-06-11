# Research: sources/bpf-next/include/cxl/mailbox.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/cxl/mailbox.h`
CXL mailbox command ABI: `cxl_mbox_cmd` models one hardware command submission, while `cxl_mailbox` tracks enabled/exclusive commands, payload sizing, locking/waiting, device transport callback, and feature capability. Integration role is the command transport beneath CXL mem/features management. Study `size_out` as both input cap and output actual size, plus the mutex/rcuwait synchronization contract.
