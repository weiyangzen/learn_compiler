# Research: sources/bpf-next/include/linux/ceph/ceph_frag.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/ceph_frag.h`
Purpose: encode and manipulate Ceph directory “frags”, a masked subset of a 24-bit logical value space packed with an 8-bit prefix length into `__u32`. Important helpers are `ceph_frag_make`, `ceph_frag_mask`, `ceph_frag_contains_value`, `ceph_frag_make_child`, `ceph_frag_next`, plus external `ceph_frag_compare`; it integrates with directory fragmentation/routing logic, and study should focus on bit packing, left/rightmost semantics, and implicit assumptions like valid `b <= 24`.
