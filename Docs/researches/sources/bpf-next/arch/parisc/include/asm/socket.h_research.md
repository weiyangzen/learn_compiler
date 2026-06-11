# Research: sources/bpf-next/arch/parisc/include/asm/socket.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/socket.h`
Overrides `SOCK_NONBLOCK` because PA socket-type bits clash with the generic `O_NONBLOCK` value. This is a userspace ABI quirk, not an implementation detail.
