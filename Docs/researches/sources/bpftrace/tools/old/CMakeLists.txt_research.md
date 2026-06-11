# Research: sources/bpftrace/tools/old/CMakeLists.txt

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tools/old/CMakeLists.txt`
Purpose: installs legacy `*.bt` scripts from `tools/old`. Unlike the parent, it uses `install(FILES ...)`.

Dependencies: simple CMake glob + install. Integration role: keeps older scripts packaged separately under `.../tools/old`.

Risks/study notes: difference between `PROGRAMS` and `FILES` suggests old scripts may not be expected to be executable. Same `GLOB` caveat applies.
