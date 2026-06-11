# Research: sources/bpf-next/fs/jfs/jfs_btree.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_btree.h`
- Purpose: shared B+-tree macros/stack types for JFS tree code. Important symbols are tree/page flags (`BT_ROOT`, `BT_LEAF`, etc.), metapage access macros (`BT_GETPAGE`, `BT_MARK_DIRTY`, `BT_PUTPAGE`), and traversal helpers (`struct btframe`, `struct btstack`, `BT_PUSH/POP/GETSEARCH`).
- Dependencies/integration/risk: depends on metapage infrastructure, `JFS_IP(IP)->ROOT`, and external constants like `MAXTREEHEIGHT`. Risk is macro-heavy control flow and implicit side effects; this header is compact but semantically dense, so it is worth studying with a caller open.
