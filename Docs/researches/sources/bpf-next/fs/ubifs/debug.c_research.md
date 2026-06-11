# Research: sources/bpf-next/fs/ubifs/debug.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/debug.c`
Purpose: bulk of UBIFS debug infrastructure: human-readable dumps, structural consistency checks, fault injection/power-cut emulation, and debugfs controls.

Important symbols/configuration:
- Formatting/dump helpers: `dbg_snprintf_key()`, `dbg_ntype()`, `dbg_cstate()`, `dbg_jhead()`, `ubifs_dump_*()` family.
- Consistency checkers: `dbg_check_space_info()`, `dbg_check_synced_i_size()`, `dbg_check_dir()`, `dbg_check_tnc()`, `dbg_check_idx_size()`, `dbg_check_filesystem()`, ordering checks for scan lists.
- Index traversal: `dbg_walk_index()` loads znodes as needed and runs leaf/znode callbacks.
- Fault injection: `power_cut_emulated()`, `corrupt_data()`, and wrappers `dbg_leb_write/change/unmap/map()`.
- Debugfs plumbing: per-mount files under `ubi%d_%d`, plus global `/debugfs/ubifs/*` toggles.
- `ubifs_assert_failed()` implements assert policy via panic, R/O mode, or stack dump.

Dependencies/integration:
- Reaches across most UBIFS subsystems: TNC/index, lprops/LPT, budgeting, scan, journal, UBI I/O, VFS inode state, fscrypt names, debugfs, and random/time helpers.
- `debug.h` exposes the API and flag predicates; other files call checks like `dbg_check_synced_i_size()` and use `ubifs_assert()`.

Risks:
- Heavyweight checks (`dbg_check_filesystem()`, full index walks, LEB scans) are mount/runtime diagnostics, not cheap invariants.
- Fault injection intentionally corrupts buffers or returns `-EROFS`; callers must tolerate partially written media during tests.
- Several dump/check paths assume specific locks are or are not held; misuse can deadlock or produce misleading state.

Study notes:
- `dbg_check_filesystem()` builds an RB-tree of inferred inode metadata from leaves, then compares against inode nodes: useful for understanding UBIFS invariants.
- The debugfs boolean parser only accepts leading `'0'` or `'1'`.
- The saved-free-space logic temporarily zeroes `c->freeable_cnt` to avoid lazy-lprops skew.
