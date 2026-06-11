# Research: sources/bcc/tools/cachetop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/cachetop.py`
Purpose: curses UI showing per-process cache access/miss/dirty counts and read/write hit percentages over intervals.
Important symbols/config: BPF `counts` key includes `{nf,pid,uid,comm}`; user space groups by `"pid-uid-comm"` and computes access/miss/read-hit/write-hit fields, then sorts interactively.
Dependencies/integration: same hook set and fallbacks as `cachestat`; uses `pwd.getpwuid`, `/proc/meminfo`, and curses input for sort direction/field.
Risks/study notes: hit-percentage math is simplistic and based on sampled counters, not actual cache semantics; grouping by decoded `comm` can merge threads with same name under same pid/uid string key; curses UI truncates to terminal height.
