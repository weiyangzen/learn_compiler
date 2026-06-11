# Research: sources/bcc/cmake/CmakeUninstall.cmake.in

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/CmakeUninstall.cmake.in`
- Purpose: generated uninstall script removing files recorded in CMake install manifests.
- Important symbols/deps: `UninstallManifest()` reads manifest lines, removes each file via `cmake -E remove`, and errors on removal failure; invoked for both main and Python install manifests.
- Integration/risk/study: depends entirely on manifest correctness; it only removes files, not empty directories or side effects created outside install manifests.
