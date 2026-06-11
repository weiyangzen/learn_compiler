# Research: sources/bpf-next/include/linux/sort.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/sort.h`
Public prototypes for the kernel’s generic sorting helpers. It provides `sort_r()`/`sort()` and nonatomic variants that periodically call `cond_resched()`, plus the small `cmp_int(l, r)` three-way comparison macro. Dependencies are comparator/swap typedefs from `linux/types.h`. Integration role is utility-level: users provide element count/size and comparison functions, with nonatomic variants intended for large sorts in sleepable contexts to avoid long non-preemptible CPU occupation.
