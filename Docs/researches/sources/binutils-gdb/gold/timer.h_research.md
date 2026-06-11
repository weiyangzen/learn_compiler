# Research: sources/binutils-gdb/gold/timer.h

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/timer.h`
- Purpose: declares the `Timer` API and `TimeStats` data structure.
- Important symbols/configuration: `TimeStats { long user, sys, wall; }`, three-pass storage `pass_times_[3]`, noncopyable private copy operations.
- Dependencies: none beyond surrounding gold headers at include sites.
- Integration role: lightweight public utility header for code that wants elapsed/pass timing.
- Risks: fixed pass count of 3 is hard-coded in assertions and storage.
- Study notes: API is intentionally minimal; all values are documented as milliseconds.
