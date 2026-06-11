# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_time.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_time.h`
Purpose: time/date match ABI. Important symbols: `xt_time_info`, flags `XT_TIME_LOCAL_TZ` and `XT_TIME_CONTIGUOUS`, all-days/all-weekdays constants. Integration role: lets rules match calendar windows and weekday masks; risks/study notes: userspace must encode daytime as seconds and monthdays as bitmap.
