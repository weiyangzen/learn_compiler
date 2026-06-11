# Research: sources/bpf-next/drivers/tee/qcomtee/qcomtee_msg.h

Source group: `group-003361-3d2d3f733ffd`
Grouped report: `Docs/researches/groups/group-003361-3d2d3f733ffd_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/qcomtee_msg.h`
- Purpose/integration: QCOMTEE transport ABI definition for direct invoke, callback, and async message layouts, argument counting/iteration helpers, object ID namespace rules, and transport error mapping.
- Key symbols/risks/study notes: `struct qcomtee_msg_object_invoke`, `struct qcomtee_msg_callback`, `union qcomtee_msg_arg`, `QCOMTEE_MSG_OBJECT_NS_BIT`, and count-field helpers are used throughout `core.c` and `async.c`; `qcomtee_msg_set_result()` translates Linux errno-like failures to protocol error codes. This is the binary contract for SCM payloads, so count encoding and buffer offset alignment are especially important to study.
