# Research: sources/bpf-next/include/uapi/linux/oom.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/oom.h`
Purpose: constants for procfs OOM tuning ABI. The entire interface is the value ranges for `oom_score_adj` and legacy `oom_adj` (`OOM_SCORE_ADJ_MIN/MAX`, `OOM_DISABLE`, `OOM_ADJUST_MIN/MAX`). Risks/study: the file is tiny but security/behavior sensitive because these numeric values directly control whether a task is killable.
