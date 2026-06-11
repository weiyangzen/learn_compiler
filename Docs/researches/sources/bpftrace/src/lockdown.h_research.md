# Research: sources/bpftrace/src/lockdown.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/lockdown.h`
- Purpose: small interface for lockdown detection.
- Important symbols: `LockdownState` enum and `detect()/emit_warning()`.
- Dependencies: `<iostream>`.
- Integration role: isolates kernel-lockdown probing so CLI/startup code can stay policy-focused.
- Risks: none beyond the coarse `Unknown` fallback encoded in the API.
- Study notes: header documents that `Unknown` means detection failure, not necessarily unlocked.
