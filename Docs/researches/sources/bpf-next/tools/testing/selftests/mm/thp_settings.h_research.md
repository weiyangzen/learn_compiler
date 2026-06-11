# Research: sources/bpf-next/tools/testing/selftests/mm/thp_settings.h

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/thp_settings.h`
Purpose: public interface for THP sysfs state management used by multiple THP-related selftests. It defines enums for THP/defrag/shmem modes, `NR_ORDERS`, and the `thp_settings`, `khugepaged_settings`, `hugepages_settings`, and `shmem_hugepages_settings` data structures, plus the read/write/save/restore function prototypes. Dependencies are minimal C types and booleans; implementation lives in `thp_settings.c`. Integration role: this header is the configuration model shared by tests like `prctl_thp_disable.c` and other THP suites.
