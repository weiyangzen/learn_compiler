# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_transport.c

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_transport.c`
- Purpose: transport-plugin registry for iSCSI target backends.
- Important symbols/config: global `g_transport_list`, `transport_mutex`, and four operations: `iscsit_get_transport`, `iscsit_put_transport`, `iscsit_register_transport`, `iscsit_unregister_transport`.
- Dependencies/integration/risk/study: depends on module refcounting (`try_module_get`/`module_put`) and list membership of `struct iscsit_transport`; integration role is simple but central because connection code must acquire a transport implementation by type; risk is limited to registry lifetime discipline and assuming `owner` is always valid in `put`.
