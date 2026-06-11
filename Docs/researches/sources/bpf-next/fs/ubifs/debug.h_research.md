# Research: sources/bpf-next/fs/ubifs/debug.h

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/debug.h`
Purpose: public debug interface for UBIFS internals. It defines debug state structs, assertions, debug-print macros, feature toggles, and prototypes for dump/check/fault-injection/debugfs entry points.

Important symbols/configuration:
- Callback typedefs: `dbg_leaf_callback`, `dbg_znode_callback`.
- `struct ubifs_debug_info`: per-mount debug state including old root tracking, power-cut emulation state, saved budgeting/lprops snapshots, per-mount debugfs dentries, and bitfield toggles.
- `struct ubifs_global_debug_info`: global debug toggle bitfields.
- `ubifs_assert()` and `ubifs_assert_cmt_locked()` macros.
- Category-specific debug log macros such as `dbg_gen`, `dbg_tnc`, `dbg_budg`, `dbg_rcvry`.
- Inline predicates `dbg_is_chk_gen()`, `dbg_is_chk_index()`, `dbg_is_chk_fs()`, `dbg_is_tst_rcvry()`, etc., merging global and per-FS settings.

Dependencies/integration:
- Depends on UBIFS core types from `ubifs.h` and kernel debug primitives like `pr_debug`.
- Consumed across the filesystem for gated assertions/checks and for registration of debug lifecycle hooks.

Risks:
- `ubifs_assert()` is runtime-active and its behavior depends on `assert_action`; it is not a compile-time-only assertion.
- Debug flag accessors dereference `c->dbg`, so `ubifs_debugging_init()` must have run before use.

Study notes:
- `UBIFS_DFS_DIR_LEN` is hard-coded from formatted device/volume naming assumptions; it is defensive but easy to overlook.
- One declared symbol, `dbg_get_key_dump()`, is only a prototype in the visible subset; its implementation is elsewhere.
