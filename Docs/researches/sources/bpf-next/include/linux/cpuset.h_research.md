# Research: sources/bpf-next/include/linux/cpuset.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpuset.h`
Cpuset scheduling and memory-placement interface: static-key enablement, task allowed CPU/mem queries, rebuild hooks, mems_allowed retry protocol, and many fast-path fallbacks when `CONFIG_CPUSETS=n`. It integrates scheduler domains, page allocator decisions, cgroups, and task affinity; important risks are the static-key ordering assumptions around `read_mems_allowed_begin()/retry()` and the fact that disabled builds silently degrade to topology-wide defaults.
