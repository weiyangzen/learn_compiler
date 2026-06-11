# Research: sources/bpf-next/samples/bpf/sockex3_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sockex3_user.c`
Loads the multi-program object, finds `main_prog`, attaches only that program to a raw socket, generates ping or `netperf`, and prints flow-key stats from `hash_map`. It depends on the kernel object’s internal naming (`main_prog`) and on tail-call map initialization having happened at load time. Integration role is a demonstration of multi-program socket filtering with richer keys. Risk is protocol interpretation simplification: userspace prints flow fields as IPv4 addresses/ports without validating actual address family.
