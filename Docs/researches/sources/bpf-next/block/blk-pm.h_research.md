# Research: sources/bpf-next/block/blk-pm.h

Source group: `group-000964-99ec457a0750`
Grouped report: `Docs/researches/groups/group-000964-99ec457a0750_research.md`

## `sources/bpf-next/block/blk-pm.h`
- Purpose: lightweight PM helpers used on fast paths, with `CONFIG_PM` gating.
- Important symbols/configuration: `blk_pm_resume_queue()`, `blk_pm_mark_last_busy()`.
- Dependencies: depends on queue `dev`, `rpm_status`, `blk_queue_pm_only()`, `RQF_PM`, and runtime PM core.
- Integration role: lets I/O paths cheaply decide whether a queue must be resumed before use, and ensures non-PM requests refresh runtime-PM last-busy timestamps.
- Risks: semantics differ sharply under `CONFIG_PM=n`, where helpers become no-ops / always-allow; callers must tolerate both. `blk_pm_mark_last_busy()` intentionally excludes PM-tagged requests.
- Study notes: this header explains why request flags matter for PM accounting and why PM wakeups are coupled to queue state, not individual bios.
