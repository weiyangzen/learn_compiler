# Research: sources/bcc/tools/old/wakeuptime.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/wakeuptime.py`
Purpose: aggregates sleep-to-wakeup delay by waker kernel stack and target comm. Important symbols: `start`/`counts` maps, `offcpu()` on `schedule`, `waker()` on `try_to_wake_up`, manual `get_frame()`, and folded output `waker-stack;target`. Dependencies/integration: supports x86_64 and arm64 via compile-time address-range checks, unlike some other old stack walkers. Risks/study notes: start timestamps are recorded for every scheduled-out task before filtering, then filtering is applied on wake; this is simple but less selective; still fixed-depth and kernel-stack-only.
