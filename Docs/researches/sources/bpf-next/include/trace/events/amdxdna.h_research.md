# Research: sources/bpf-next/include/trace/events/amdxdna.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/amdxdna.h`
- Purpose: tracepoints for AMD XDNA driver debugging, job scheduling, mailbox traffic, and IRQ handling.
- Important symbols/configuration: `amdxdna_debug_point` logs a named numeric checkpoint and string. `xdna_job` logs scheduler fence context/seqno plus a driver sequence. `xdna_mbox_msg` is a reusable event class instantiated for `mbox_set_tail` and `mbox_set_head`. `mbox_irq_handle` logs mailbox IRQ handling.
- Dependencies/integration: depends on `drm/gpu_scheduler.h` and `linux/tracepoint.h`. It uses `drm_sched_job->s_fence->finished` fields, so it is tied to DRM scheduler fence layout.
- Risks/study notes: these are lightweight driver-centric traces but read nested fence pointers directly; nullability/lifetime must be guaranteed by call sites. Format strings mix `%llu` and `%lld` for sequence values, so signedness should be checked if those types change.
