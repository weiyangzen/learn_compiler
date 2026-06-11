# Research: sources/bpf-next/include/linux/sched/prio.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/prio.h`
Purpose: scheduler priority/nice constants and conversions. It defines the numeric ranges for deadline, RT, and normal priorities.
Key symbols: `MAX_NICE`, `MIN_NICE`, `MAX_RT_PRIO`, `MAX_DL_PRIO`, `MAX_PRIO`, `DEFAULT_PRIO`, `NICE_TO_PRIO()`, `PRIO_TO_NICE()`, `nice_to_rlimit()`, `rlimit_to_nice()`.
Integration / risks / study notes: lower numeric `prio` means higher scheduling priority, which is easy to invert mentally. The header is foundational for `task_nice()`, RT/DL tests, userspace interfaces, and any tooling interpreting scheduler priority values.
