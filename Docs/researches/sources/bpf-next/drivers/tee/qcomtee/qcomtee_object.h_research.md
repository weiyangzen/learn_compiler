# Research: sources/bpf-next/drivers/tee/qcomtee/qcomtee_object.h

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/qcomtee_object.h`
- Purpose: public object model for Qualcomm TEE object IPC. It defines object kinds, argument encoding, invoke context state, callback-object ops, refcount helpers, and iterator macros used by the rest of `qcomtee`.
- Important symbols: `enum qcomtee_object_type`, `enum qcomtee_arg_type`, `QCOMTEE_ARGS_PER_TYPE`, `QCOMTEE_ARGS_MAX`, `struct qcomtee_arg`, `struct qcomtee_object_invoke_ctx`, `struct qcomtee_object_operations`, `struct qcomtee_object`, `qcomtee_object_do_invoke()`, `qcomtee_object_user_init()`, `qcomtee_object_get()/put()`.
- Dependencies/integration: depends on generic TEE types such as `struct tee_context` and `struct tee_shm`; this header is the contract between QTEE transport/marshalling code, callback-object hosting in the kernel, and userspace-supplicant object bridging.
- Risks/study notes: argument arrays are sentinel-terminated with `QCOMTEE_ARG_TYPE_INV`, so malformed arrays can overrun scans; ownership rules are subtle, especially for callback (`CB`) input/output objects and async notification paths; `NULL_QCOMTEE_OBJECT` is encoded as literal `0`, so null-object handling is explicit rather than implicit.
