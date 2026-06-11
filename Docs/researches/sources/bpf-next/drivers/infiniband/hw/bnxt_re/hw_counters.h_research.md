# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.h

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.h`
- Purpose: declares the stats index space, resource watermark/counter structs, and public stats APIs.
- Important symbols: `enum bnxt_re_hw_stats`, `BNXT_RE_NUM_STD_COUNTERS`, `struct bnxt_re_res_cntrs`, `struct bnxt_re_rstat`, and `struct bnxt_re_stats`.
- Dependencies: expects `bnxt_qplib_roce_stats` and `bnxt_qplib_ext_stat` from the qplib layer, and RDMA core types for allocator/query prototypes.
- Integration role: provides the shared layout stored in `rdev->stats` and indexed by `hw_counters.c` and debugfs.
- Risks: enum ordering is part of the exported stats table contract; any insertion in the middle would renumber later counters unless all users update in lockstep.
- Study notes: resource counters and watermarks are tracked alongside hardware stats, which explains why `debugfs.c` can report “watermark” values without querying hardware.
