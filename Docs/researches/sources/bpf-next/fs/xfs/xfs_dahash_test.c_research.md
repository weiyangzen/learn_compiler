# Research: sources/bpf-next/fs/xfs/xfs_dahash_test.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dahash_test.c`
- Purpose: boot/init-time self-test for directory/attribute hash functions using fixed random input slices and expected outputs.
- Important symbols: `test_buf` (4096-byte corpus), `test[]` (100 cases with offsets/lengths/expected hashes), `xfs_dahash_test`.
- Dependencies/configuration: exercises `xfs_da_hashname` and `xfs_ascii_ci_hashname`; uses `__initdata`/`__init` so test data and code are reclaimable after init.
- Integration role: catches silent algorithm regressions in hash implementations that affect directory/attr indexing compatibility.
- Risks: coverage is deterministic and narrow; it validates function outputs, not broader dir/attr semantics. A mismatch returns `-ERANGE` after logging only the failure count.
