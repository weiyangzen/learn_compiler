# Research: sources/bpf-next/samples/bpf/offwaketime_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/offwaketime_user.c`
Loads the offwaketime BPF object, attaches all programs, optionally waits a user-supplied delay, then prints aggregated stacks by resolving stack IDs through `stackmap` and kernel symbols from `/proc/kallsyms`. Key logic is `print_stack`, `print_stacks`, and collision/error reporting for negative stack IDs. Dependencies are libbpf and `trace_helpers.h` symbol loading. Risks are output stability and stackmap collision handling; this is a reporting tool more than a hardened application.
