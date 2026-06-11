# Research: sources/bpf-next/include/xen/interface/event_channel.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/interface/event_channel.h`
Public Xen event-channel wire ABI defining port type, all `EVTCHNOP_*` operations and payload structs, status enums, FIFO control structures, and priority constants. It underpins `xen/events.h`; risks are strict ABI layout requirements and semantic complexity across interdomain, virq, pirq, ipi, 2-level, and FIFO delivery models.
