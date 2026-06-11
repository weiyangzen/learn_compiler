# Research: sources/bpf-next/include/linux/mvebu-pmsu.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mvebu-pmsu.h`
- Purpose: exposes a PMSU DFS request hook for Armada/MVEBU v7 systems.
- Important symbols: `mvebu_pmsu_dfs_request(int cpu)`.
- Dependencies/integration: real implementation only exists under `CONFIG_MACH_MVEBU_V7`; otherwise the inline stub returns `-ENODEV`.
- Risks/study notes: callers must treat absence of platform support as a normal runtime case.
