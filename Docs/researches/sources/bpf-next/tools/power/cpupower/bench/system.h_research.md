# Research: sources/bpf-next/tools/power/cpupower/bench/system.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/system.h`
Purpose: declarations for benchmark system helpers.

Important symbols/configuration: exposes time getter, governor/affinity/priority setters, and `prepare_user()/prepare_system()`.

Dependencies: `parse.h` for `struct config`.

Integration role: small header glue across benchmark modules.

Risks/study notes: none beyond the semantics of the implementation functions.
