# Research: sources/bpf-next/net/ceph/crush/crush.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crush/crush.c`
- Purpose: provides CRUSH map/bucket teardown and generic bucket weight accessors.
- Important symbols and deps: `crush_get_bucket_item_weight()` switches on bucket algorithm, while `crush_destroy_*()` and `crush_destroy()` free bucket/rule/name/choose-arg allocations depending on kernel/non-kernel build.
- Integration, risks, study notes: this is lifecycle support for CRUSH maps consumed by the mapper; unknown bucket algorithms silently yield weight `0` or skip destroy logic, so enum drift would be dangerous.
