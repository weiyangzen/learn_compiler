# Research: sources/bpf-next/tools/perf/util/env.h

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/env.h`
Data model for perf runtime environment: topology (`cpu_topology_map`, NUMA, memory, hybrid nodes, caches, domains), PMU capability storage, BPF/BTF trees under `HAVE_LIBBPF_SUPPORT`, cgroup tree, time-conversion state, and the exported APIs for init/read/lookup/free operations.  
Study notes/risk: this header is central to many perf subsystems because it carries both host metadata and session-derived metadata, so fields such as `e_machine`, `e_flags`, `pmu_caps`, and the optional BPF trees are ABI-relevant within perf’s own codebase and need initialization/teardown discipline.
