# Research: sources/bpf-next/include/linux/win_minmax.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/win_minmax.h`
Declares a compact rolling min/max tracker used by networking and congestion-control style code. The state is just three `minmax_sample`s in `struct minmax`, with `minmax_get()` and `minmax_reset()` inline and the real rolling algorithms declared as `minmax_running_max()` / `minmax_running_min()`. Integration is simple and header-only except for the algorithm implementations; study note is that time/value are 32-bit, so wraparound behavior belongs to the out-of-line algorithm and must be understood there.
