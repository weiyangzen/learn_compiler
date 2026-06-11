# Research: sources/bpf-next/fs/ext4/mballoc-test.c

Source group: `group-003572-4a0653c66f3d`
Grouped report: `Docs/researches/groups/group-003572-4a0653c66f3d_research.md`

## `sources/bpf-next/fs/ext4/mballoc-test.c`
Purpose: KUnit test harness for ext4 multiblock allocator logic. It builds a minimal fake ext4 superblock/group environment, stubs required metadata/bitmap callbacks, and validates allocator helpers such as simple allocation/free, buddy generation, bitmap marking, and mark/free diskspace behavior.

Important symbols/configuration: fixture structs `mbt_ext4_super_block`, `mbt_ctx`, and `mbt_grp_ctx` hold synthetic superblock/group state; macros `MBT_SB`, `MBT_CTX`, `MBT_GRP_CTX` retrieve that state. `mbt_ext4_alloc_super_block()`, `mbt_init_sb_layout()`, `mbt_ctx_init()`, and `mbt_mb_init()` create the test filesystem layout and initialize `ext4_mb_init()`. Static stubs replace `ext4_read_block_bitmap_nowait`, `ext4_wait_block_bitmap`, `ext4_get_group_desc`, and `ext4_mb_mark_context`. Core tests are `test_new_blocks_simple`, `test_free_blocks_simple`, `test_mb_generate_buddy`, `test_mb_mark_used`, `test_mb_free_blocks`, `test_mark_diskspace_used`, and slow benchmark-style `test_mb_mark_used_cost`. Parameterization comes from `mbt_test_layouts` and `KUNIT_ARRAY_PARAM`.

Dependencies: uses KUnit plus ext4 internal test entry points exposed by included headers, e.g. `ext4_mb_new_blocks_simple_test`, `ext4_free_blocks_simple_test`, `ext4_mb_generate_buddy_test`, `ext4_mb_load_buddy_test`, `mb_mark_used_test`, `mb_free_blocks_test`, `ext4_mb_mark_diskspace_used_test`. It depends on ext4 buddy/bitmap primitives (`mb_set_bits`, `mb_find_next_zero_bit_test`, `ext4_get_group_info`, `ext4_lock_group`) and enough VFS/superblock machinery to let `ext4_mb_init()` run.

Integration role: this is not production allocator code; it is a white-box regression harness around ext4 mballoc internals. The file provides a controlled environment where allocator state transitions can be compared against expected bitmap/buddy/group-info outcomes across multiple block sizes, without requiring a real mounted filesystem.

Risks: the tests rely on stubs and synthetic invariants, so they validate internal algorithms but not full-stack integration with real IO, journaling, or concurrency. Some helpers explicitly avoid zero-length cases because production code would `BUG` or `WARN`, which means edge semantics are documented but not deeply exercised. Randomized range generation via `get_random_u32()` broadens coverage but can reduce exact reproducibility. The slow cost test measures `jiffies`, so it is only a coarse estimate, not a stable benchmark.

Study notes: this file is useful for learning ext4 mballoc data structures. `mbt_generate_buddy()` mirrors the expected buddy-tree construction logic and is the clearest place to study how free extents collapse into higher orders and how `bb_counters`, `bb_first_free`, `bb_free`, `bb_fragments`, and `bb_largest_free_order` are derived. The fixture setup around `mbt_kunit_init()` also shows the minimal ext4 state needed to bring up the allocator in isolation.
