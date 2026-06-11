# Research: sources/bpftrace/cmake/Version.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/Version.cmake`
- Purpose: Generates an up-to-date version header and encodes minimum supported kernel version constants.
- Important symbols/configuration: `BPFTRACE_BASE_VERSION`, `BPFTRACE_VERSION`, git short hash probe, `MIN_KERNEL_VERSION_*`.
- Dependencies/integration: Included during configure to create `version.h`.
- Risks and study notes: Git hash is optional fallback; minimum kernel version is fixed here, so changing support policy requires updating this script.
