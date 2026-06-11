# Research: sources/bpf-next/samples/bpf/spintest_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/spintest_user.c`
Loads the spintest object, attaches all programs, periodically walks `my_map` to print probed function symbols, then clears the map and repeats. Dependencies are libbpf and `trace_helpers.h` kallsyms resolution. Integration role is lightweight observability for the spintest kernel probes. Risk is map iteration/delete races against ongoing probe updates and an arbitrary fixed `links[20]` capacity.
