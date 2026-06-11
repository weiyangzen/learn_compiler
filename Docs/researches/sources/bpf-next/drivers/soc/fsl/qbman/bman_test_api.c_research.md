# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman_test_api.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_test_api.c`
- Purpose: functional API self-test for BMan pool create/release/acquire semantics.
- Important symbols: `NUM_BUFS`, `LOOPS`, and `BMAN_TOKEN_MASK`; `bufs_init()`, `bufs_cmp()`, `bufs_confirm()`; `bman_test_api()` creates a pool, releases buffers in batches, reacquires them, and validates one-to-one recovery.
- Dependencies/integration: exercises exported `bman_new_pool()`, `bman_release()`, `bman_acquire()`, and `bman_free_pool()`, with behavior conditioned by `bman_ip_rev`.
- Risks: uses synthetic buffer addresses, so revision-specific address masking must be accounted for; failures mostly manifest as warnings and logs rather than structured test output.
- Study notes: comparison logic explicitly documents the 40-bit-address limitation on BMan revisions 2.0/2.1.
