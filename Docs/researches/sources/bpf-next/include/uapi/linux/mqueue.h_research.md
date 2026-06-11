# Research: sources/bpf-next/include/uapi/linux/mqueue.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mqueue.h`
- Purpose: POSIX message queue UAPI constants and `mq_attr` layout, plus Linux-specific notification cookie rules.
- Important symbols/deps: `MQ_PRIO_MAX`, `MQ_BYTES_MAX`, `struct mq_attr`, and `NOTIFY_*`/`NOTIFY_COOKIE_LEN`.
- Integration/risk/study notes: The SIGEV_THREAD note describes a user-space/netlink implementation detail that is easy to miss if only looking for constants; `mq_attr` uses `__kernel_long_t`, so ABI width varies by arch.
