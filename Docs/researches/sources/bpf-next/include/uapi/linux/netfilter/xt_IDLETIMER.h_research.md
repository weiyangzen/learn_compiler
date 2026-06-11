# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_IDLETIMER.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_IDLETIMER.h`
Purpose: target payload for idle timer triggers. Important symbols: `MAX_IDLETIMER_LABEL_SIZE`, `XT_IDLETIMER_ALARM`, `idletimer_tg_info` and `_v1` with timeout/label/type/pointer. Integration role: creates named timers and optional netlink signaling for Android-like power policies; risks/study notes: revisioned struct adds fields while preserving label size and pointer alignment.
