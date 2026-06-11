# Research: sources/bpf-next/include/trace/events/task.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/task.h`
- Purpose: traces generic task creation, rename, and unknown `prctl()` usage.
- Important symbols/configuration: `task_newtask` logs PID, `comm`, clone flags, and `oom_score_adj`; `task_rename` logs old/new names and OOM score adjustment; `task_prctl_unknown` captures unsupported option and raw arguments.
- Dependencies/integration/risk/study notes: depends on `task_struct` and signal state. Visible risk: `task_rename` uses `entry->oldcomm` / `entry->newcomm` instead of `__entry->...` in `TP_fast_assign`, which looks like a real typo in the tracepoint body and would not match the rest of the tracepoint API usage shown here.
