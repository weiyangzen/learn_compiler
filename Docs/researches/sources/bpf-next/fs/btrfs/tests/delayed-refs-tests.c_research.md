# Research: sources/bpf-next/fs/btrfs/tests/delayed-refs-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/delayed-refs-tests.c`
- Purpose: verifies delayed-ref creation, merging, selection ordering, and teardown for both metadata and data references.
- Important symbols: `ref_head_check` and `ref_node_check` model expected head/node state; `validate_ref_head()` and `validate_ref_node()` compare actual delayed-ref objects against expectations. `simple_tests()` checks one ref at a time across tree/data/shared variants. `merge_tests()` stresses add/drop collapsing, sign changes in `ref_mod`, and elimination of redundant nodes. `select_delayed_refs_test()` verifies adds are selected before drops even when RB-tree ordering might differ.
- Dependencies: uses delayed-ref root/head/node internals, transaction scaffolding, `btrfs_ref` initialization helpers, and manual cleanup helpers `delete_delayed_ref_head()` / `delete_delayed_ref_node()` that directly manipulate RB trees and lists.
- Integration role: acts as a regression net around one of the core transaction accounting structures used by extent reference updates.
- Risks: tests reach into internal data structures and cleanup paths, so they are tightly coupled to representation details; if delayed-ref invariants or selection policies change intentionally, these tests will need synchronized updates.
- Study notes: follow the state machine around `ref_mod`, `total_ref_mod`, and node action. The merge tests are especially useful for understanding when delayed refs collapse to only a head and when a node should still remain.
