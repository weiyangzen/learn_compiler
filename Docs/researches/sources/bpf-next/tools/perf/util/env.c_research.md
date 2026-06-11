# Research: sources/bpf-next/tools/perf/util/env.c

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/env.c`
Implements `struct perf_env` lifecycle and lazy population: BPF/BTF RB-tree insertion/lookup under rwsems, teardown via `perf_env__exit`, lazy reads for arch/CPUID/PMU mappings/topology, PMU capability capture, NUMA lookup caching, and helper predicates such as `perf_env__kernel_is_64_bit` and x86 vendor checks.  
Integration/risk: this is the runtime environment cache shared across perf tools, but there are several sharp edges visible here: `perf_env__set_cmdline` stores argument pointers rather than deep-copying contents despite the comment, x86 vendor detection caches globally in static variables across env instances, and `perf_env__find_br_cntr_info` assumes PMU capability storage exists before dereferencing it.
