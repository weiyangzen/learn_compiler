# Research: sources/bpf-next/fs/proc/softirqs.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/softirqs.c`
- Purpose: implements `/proc/softirqs`.
- Important symbols/config: `show_softirqs()`, `proc_softirqs_init()`, permanent PDE marker via `pde_make_permanent()`.
- Dependencies/integration: reads `softirq_to_name[]` and per-CPU `kstat_softirqs_cpu()`, then emits a CPU-column table using seq_file.
- Risks/study notes: simple formatting code; output width is tied to `for_each_possible_cpu`, so offline CPUs still appear.
