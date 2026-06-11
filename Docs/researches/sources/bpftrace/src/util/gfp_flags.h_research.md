# Research: sources/bpftrace/src/util/gfp_flags.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/gfp_flags.h`
Defines kernel GFP bit positions, bit helpers, individual and compound flag constants, and the `GFPFlags` formatter API. It encodes a local mirror of Linux `gfp_types.h`. Integration role: allows decoding without depending on target kernel headers at runtime. Risk: this mirror can drift from newer kernels.
