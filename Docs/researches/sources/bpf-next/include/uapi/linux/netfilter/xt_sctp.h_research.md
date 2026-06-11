# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_sctp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_sctp.h`
Purpose: SCTP match ABI. Important symbols: port flags, chunk bitmap utilities, `xt_sctp_flag_info`, `xt_sctp_info`, inline chunkmap helpers. Integration role: matches SCTP ports, chunk presence, and per-chunk flags; risks/study notes: bitmap helper macros/inline functions are part of expected userspace tooling behavior.
