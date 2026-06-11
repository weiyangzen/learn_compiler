# Research: sources/bpftrace/src/tracefs/tracefs.cpp

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/tracefs/tracefs.cpp`
Purpose: resolves the active tracing filesystem root and common event-format paths. Important symbols: `path()`, `path(file)`, `event_format_file`, and constants `DEBUGFS_TRACEFS`/`TRACEFS`. Dependencies: `access(2)` and `tracefs.h`. Integration role: normalizes whether tracing is exposed under debugfs or standalone tracefs for the rest of bpftrace. Risks/study notes: root choice is cached in a static bool on first call; if mount state changes after startup, later calls will not re-detect.
