# Research: sources/bpf-next/include/linux/l2tp.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/l2tp.h`
Minimal wrapper for L2TP-over-IP support, just including IPv4/IPv6 socket headers and the UAPI L2TP definitions. Its integration role is to provide a kernel-internal include path for L2TPv3 users without redefining protocol ABI.

There is no logic here; study should move to the UAPI header or implementation files.
