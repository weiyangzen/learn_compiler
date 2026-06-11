# Research: sources/bpf-next/include/scsi/scsi_transport_iscsi.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport_iscsi.h`
Purpose: iSCSI transport class API and class object model for sessions, connections, endpoints, interfaces, and firmware flashnodes. Important symbols are `struct iscsi_transport` callback table, `iscsi_cls_session`, `iscsi_cls_conn`, `iscsi_endpoint`, `iscsi_iface`, flashnode session/conn structs, connection/session state enums, and numerous create/add/remove/block/unblock helpers. Dependencies are device core, lists, mutexes, `iscsi_if.h`, host core, and BSG. Integration role: this is the control-plane contract between generic iSCSI class code and specific software/offload transports, distinct from `libiscsi`’s task/session datapath internals. Risks/study notes: session/connection state machines span sysfs devices, work items, recovery timers, and endpoint binding; callback surface is large and includes both legacy connection APIs and firmware/flashnode management, so implementations can easily be partial and must signal unsupported params correctly.
