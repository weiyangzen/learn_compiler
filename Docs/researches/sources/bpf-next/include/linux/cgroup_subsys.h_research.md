# Research: sources/bpf-next/include/linux/cgroup_subsys.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cgroup_subsys.h`
Purpose: manifest of registered cgroup subsystems generated via repeated `SUBSYS()` expansion under config guards. Integration role is enum/global/static-key generation elsewhere, and the main study note is that ordering here defines subsystem IDs and thus affects array indexing across cgroup core.
