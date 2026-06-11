# Research: sources/bpf-next/net/netfilter/xt_IDLETIMER.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_IDLETIMER.c`
- Purpose: `IDLETIMER` target maintaining named timers exposed in sysfs and notifying userspace on expiry.
- Key symbols: global timer list, `struct idletimer_tg`, revision-0 timer vs revision-1 alarm/timer support, `idletimer_tg_show()`, create/check/destroy paths.
- Dependencies: `timer_list`, `alarmtimer`, `work_struct`, sysfs file creation under class/device `xt_idletimer/timers`, shared label-based reference counting.
- Integration role: matching packets reset named idle timers; expiry triggers `sysfs_notify` and, for v1 creation, a `KOBJ_ADD` uevent.
- Risks/study notes: label uniqueness is global within module instance, not per-rule; refcounted shared timers mean replacing a rule with different timer type for same label is rejected; v1 explicitly rejects `send_nl_msg`.
