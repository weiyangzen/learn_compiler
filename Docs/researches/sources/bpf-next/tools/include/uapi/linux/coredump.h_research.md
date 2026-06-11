# Research: sources/bpf-next/tools/include/uapi/linux/coredump.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/coredump.h`
Purpose: defines a socket-based coredump request/ack protocol between kernel and userspace. Key ABI pieces are the feature flags (`COREDUMP_KERNEL`, `COREDUMP_USERSPACE`, etc.), `struct coredump_req`, `struct coredump_ack`, versioned size constants, and `enum coredump_mark`; dependency is only `linux/types.h`. Integration role: the structs embed explicit size negotiation so both sides can tolerate header growth. Risks/study notes: userspace must obey the negotiated `size`/`size_ack` and mask constraints exactly, or the single-byte `coredump_mark` error markers indicate protocol failure.
