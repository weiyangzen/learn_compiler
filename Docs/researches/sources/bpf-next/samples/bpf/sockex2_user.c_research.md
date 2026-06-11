# Research: sources/bpf-next/samples/bpf/sockex2_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sockex2_user.c`
Userspace companion that attaches `sockex2_kern.o`, generates loopback ping traffic, iterates `hash_map`, and prints bytes/packet counts per destination IP. Dependencies are libbpf and the map key/value ABI from the kernel side. Integration role is straightforward reporting. Risk is output assumptions: it treats keys as IPv4 addresses only, matching the kernel sample’s chosen hash key.
