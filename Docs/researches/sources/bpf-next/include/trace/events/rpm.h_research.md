# Research: sources/bpf-next/include/trace/events/rpm.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rpm.h`
Purpose: traces runtime PM internal transitions, return values, and device runtime status changes. Important symbols/configuration: `rpm_internal` snapshots key `dev->power` state (`usage_count`, `disable_depth`, `runtime_auto`, `request_pending`, `irq_safe`, `child_count`) for `rpm_suspend`, `rpm_resume`, `rpm_idle`, and `rpm_usage`; `rpm_status` exports `enum rpm_status` values with `TRACE_DEFINE_ENUM`. Dependencies: `linux/ktime.h`, `linux/tracepoint.h`, and `struct device`. Integration role: low-level runtime-PM state visibility centered on per-device power-core bookkeeping. Risks/study notes: events are tightly coupled to `dev->power` internals, so structural kernel changes would directly affect this trace ABI.
