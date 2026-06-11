# Research: sources/bpf-next/fs/quota/kqid.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/kqid.c`
- **Purpose:** Small helper layer for typed quota IDs (`struct kqid`) covering equality, ordering, namespace mapping, and validity checks.
- **Important symbols/config:** `qid_eq`, `qid_lt`, `from_kqid`, `from_kqid_munged`, `qid_valid`. Dispatch is by `kqid.type` across `USRQUOTA`, `GRPQUOTA`, `PRJQUOTA`; default cases `BUG()`.
- **Dependencies:** Wraps generic kernel ID helpers like `uid_eq`, `gid_eq`, `projid_eq`, `from_kuid`, `from_kgid`, `from_kprojid`, and their `_munged`/`_valid` variants.
- **Integration role:** Used pervasively by quota cache lookup/hash/serialization code to compare or materialize quota IDs across namespaces. `dquot.c`, `quota_tree.c`, `quota.c`, and `netlink.c` all depend on these semantics.
- **Risks:** Invalid `type` is treated as kernel bug, not recoverable input. Namespace conversions can fail in `from_kqid`; callers that need non-failing behavior must use `from_kqid_munged`.
- **Study notes:** The key design point is that quotas are typed IDs, not raw integers. Namespace-sensitive conversion is part of ABI behavior, especially when emitting userspace-visible IDs.
