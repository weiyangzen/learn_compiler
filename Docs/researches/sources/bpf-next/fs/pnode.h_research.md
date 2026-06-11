# Research: sources/bpf-next/fs/pnode.h

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/pnode.h`
- Purpose: local interface for mount propagation code, defining mount-state predicates, clone flags, and exported propagation helpers.
- Important symbols/macros: `IS_MNT_SHARED`, `IS_MNT_SLAVE`, `IS_MNT_NEW`, `IS_MNT_UNBINDABLE`, `IS_MNT_MARKED`, `IS_MNT_LOCKED`; clone flags `CL_SLAVE`, `CL_MAKE_SHARED`, `CL_PRIVATE`, etc.; helpers `set_mnt_shared()` and `peers()`.
- Dependencies: depends on `struct mount` and `struct mountpoint` from local mount headers; function declarations bind this header to propagation and mount-copy logic implemented elsewhere.
- Integration role: provides the vocabulary and API boundary between propagation policy (`pnode.c`) and the rest of mount namespace code.
- Risks: these are low-level flag macros over mutable mount state; misuse can bypass invariants because most are raw bit tests/setters with no safety checks.
- Study notes: `peers()` is central: peer-group identity is purely `mnt_group_id != 0` equality. `IS_MNT_NEW(m)` means “not yet attached to a namespace”, which is easy to misread.
