# Research: sources/bpf-next/fs/proc/task_nommu.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/task_nommu.c`
- Purpose: NOMMU counterparts for per-task memory accounting and `/proc/<pid>/maps`.
- Important symbols/config: NOMMU `task_mem()`, `task_vsize()`, `task_statm()`, `nommu_vma_show()`, `proc_pid_maps_operations`.
- Dependencies/integration: uses `proc_mem_open()`, VMA iterator, task/mm pinning, and NOMMU-specific sharing heuristics (`is_nommu_shared_mapping`, `vm_region`).
- Risks/study notes: accounting is approximate and split into “shared” vs “non-shared” bytes rather than RSS/PSS-style data. Unlike MMU code, iteration state uses VMA start addresses directly and terminates with `-1UL`.
