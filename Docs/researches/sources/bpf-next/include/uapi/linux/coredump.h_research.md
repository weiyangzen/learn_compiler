# Research: sources/bpf-next/include/uapi/linux/coredump.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/coredump.h`
Purpose: socket-message ABI for negotiating kernel vs userspace coredump handling. Important symbols: feature flags `COREDUMP_KERNEL`, `COREDUMP_USERSPACE`, `COREDUMP_REJECT`, `COREDUMP_WAIT`; message structs `coredump_req` and `coredump_ack`; size-version constants; and result markers `enum coredump_mark`. Dependencies/integration: uses fixed-size request/ack exchanges over a coredump socket and supports forward-compatible size negotiation. Risks/study notes: size fields are central to compatibility and must not exceed kernel-advertised limits; mask validation is strict and the single-byte marker channel is the only success/failure signal after ack submission.
