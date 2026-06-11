# Research: sources/bpftrace/cmake/CmakeUninstall.cmake.in

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/CmakeUninstall.cmake.in`
- Purpose: Generated uninstall script removing files listed in `install_manifest.txt`.
- Important symbols/configuration: Reads manifest, iterates files, removes them with `cmake -E remove`.
- Dependencies/integration: Wired by top-level `uninstall` target.
- Risks and study notes: Only removes files, not directories; aborts on the first failed removal.
