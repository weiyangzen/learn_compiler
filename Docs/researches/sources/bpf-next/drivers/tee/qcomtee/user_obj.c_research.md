# Research: sources/bpf-next/drivers/tee/qcomtee/user_obj.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/qcomtee/user_obj.c`
- Purpose: implements “user objects” backed by a userspace supplicant, including request queueing, request selection/submission, and conversion between QCOMTEE object args and generic TEE ioctl params.
- Important symbols: `struct qcomtee_user_object`, `struct qcomtee_ureq`, request states `QCOMTEE_REQ_*`, `ureq_enqueue()/dequeue()/select()`, `qcomtee_user_object_dispatch()`, `qcomtee_user_object_notify()`, `qcomtee_user_param_to_object()/from_object()`, `qcomtee_user_object_select()/submit()`.
- Dependencies/integration: hangs off per-context `qcomtee_context_data` request lists/IDR and completion objects; bridges callback-object dispatch into `TEE_IOC_SUPPL_RECV` / `TEE_IOC_SUPPL_SEND`; relies on helper conversions like `qcomtee_objref_from_arg()` and `qcomtee_objref_to_arg()`.
- Risks/study notes: request lifetime is intentionally tricky because invoking threads and supplicants may die independently; `empty_ureq` keeps request IDs reserved after mid-flight aborts; argument order for OB/OO responses must match QTEE’s transport expectations exactly; release notifications are best-effort and silently dropped if queueing fails.
