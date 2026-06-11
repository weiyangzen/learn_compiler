# Research: sources/bpf-next/tools/power/cpupower/utils/cpufreq-set.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpufreq-set.c`
Implements `cpupower frequency-set` for policy or fixed-frequency writes. Key logic is `string_to_frequency()` for unit-normalized parsing (`hz`..`thz` into kHz-ish internal units), `do_new_policy()` for merged policy updates, and `do_one_cpu()` for fast-path single-attribute writes. Dependencies include cpufreq setters, cpuidle CPU-state helpers, and the global CPU bitmask selection. Integration role is the mutating counterpart to `cpufreq-info.c`, with optional expansion to related CPUs. Risks: parsing/rounding in `string_to_frequency()` is nontrivial and easy to misread; related-CPU expansion mutates the selection set while iterating; governor input is copied into a stack buffer and passed via pointer, so it is only safe because writes happen before function return.
