# Research: sources/bpftrace/tools/CMakeLists.txt

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tools/CMakeLists.txt`
Purpose: installs all `*.bt` scripts in `tools/` as executable programs under `${CMAKE_INSTALL_DATAROOTDIR}/bpftrace/tools`. It also descends into `old/`.

Dependencies: CMake `file(GLOB ...)`, `install(PROGRAMS ...)`, and the child `old` directory. Integration role: packages shipped example/helper bpftrace scripts.

Risks/study notes: `GLOB` makes the install set implicit, so additions/removals happen by filename rather than explicit manifest. Using `PROGRAMS` preserves executable semantics for top-level tools.
