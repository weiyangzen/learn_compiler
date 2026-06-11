# Research: sources/bpf-next/drivers/tee/qcomtee/core.c

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/core.c`
- Purpose/integration: Core QCOMTEE object runtime and message marshaling engine; manages kernel/QTEE object identities, refcounting, callback invocation loops, async release workqueue, and SCM-based transport exchange.
- Key symbols/risks/study notes: `qcomtee_object_do_invoke_internal()` is the central direct-invoke/callback loop; `qcomtee_prepare_msg()`, `qcomtee_update_args()`, `qcomtee_prepare_args()`, and `qcomtee_update_msg()` serialize/deserialize buffer/object args; `qcomtee_object_release()` may asynchronously queue remote `RELEASE`. The tricky parts are ownership transfer of callback objects to QTEE, RCU-protected object lookup, and retry semantics when async remote release fails.
