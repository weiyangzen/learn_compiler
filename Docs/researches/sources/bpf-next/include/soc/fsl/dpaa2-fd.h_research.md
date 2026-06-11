# Research: sources/bpf-next/include/soc/fsl/dpaa2-fd.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/dpaa2-fd.h`
Defines the DPAA2 Frame Descriptor, scatter-gather entry, and frame-list entry ABIs plus a comprehensive accessor layer. Main symbols are `struct dpaa2_fd`, `struct dpaa2_sg_entry`, `struct dpaa2_fl_entry`, format enums, mask/shift constants, and many inline get/set helpers that handle little-endian fields and packed bitfields.

Integration role is core datapath descriptor manipulation for DPAA2 enqueue/dequeue APIs. Risks are endianness, short-length flag handling, and silent corruption if callers modify raw fields instead of using helpers. Study note: this header is a descriptor API, not just a struct dump; the helpers define the intended usage model.
