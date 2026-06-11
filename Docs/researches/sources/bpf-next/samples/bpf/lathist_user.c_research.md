# Research: sources/bpf-next/samples/bpf/lathist_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/lathist_user.c`
Loads/attaches the preemption-latency BPF object, reads the histogram map, and prints per-CPU ASCII distributions every five seconds. Key logic is `get_data`, `stars`, and `print_hist`. Dependencies are libbpf and the `my_lat` map layout from the kernel object. Risks are minimal but real: `MAX_CPU=4` must match the kernel side, and there is no explicit signal cleanup path beyond normal process exit.
