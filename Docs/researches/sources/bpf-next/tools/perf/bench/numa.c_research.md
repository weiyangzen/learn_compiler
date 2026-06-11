# Research: sources/bpf-next/tools/perf/bench/numa.c

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/numa.c`
- Purpose: large NUMA benchmark harness that spawns processes/threads, allocates global/process/thread memory with configurable placement and access patterns, and reports bandwidth plus convergence behavior.
- Important symbols/configuration: `struct params`, shared `global_info`, CPU/node binding parsers (`parse_setup_cpu_list()`, `parse_setup_node_list()`), memory alloc/bind helpers, `do_work()`, `worker_thread()`, `worker_process()`, convergence analysis, and the built-in `tests[][]` suite behind `-a`.
- Dependencies/integration/risks: depends on libnuma, mempolicy syscalls, shared-memory synchronization primitives, THP/hugetlb behavior, CPU/node topology, and process forking; this file is dense and stateful, so the highest-value study path is option parsing -> init/binding -> worker memory access -> convergence reporting.
