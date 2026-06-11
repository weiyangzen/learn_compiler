# Research: sources/bpftrace/cmake/Util.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/Util.cmake`
- Purpose: Utility to strip a transitive dependency from interface link libraries.
- Important symbols/configuration: `unlink_transitive_dependency(targets, dep_to_remove)`.
- Dependencies/integration: Build-graph cleanup helper.
- Risks and study notes: Operates only on existing targets and only `INTERFACE_LINK_LIBRARIES`; silent skip for missing targets.
