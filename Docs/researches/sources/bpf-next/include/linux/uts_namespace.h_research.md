# Research: sources/bpf-next/include/linux/uts_namespace.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/uts_namespace.h`
Purpose: UTS namespace structure and lifecycle helpers. Important symbols: `struct uts_namespace`, `init_uts_ns`, `copy_utsname`, `get_uts_ns`, `put_uts_ns`, CONFIG_UTS_NS fallback behavior. Dependencies: namespace core, `uapi/linux/utsname.h`, user namespace/ucounts. Integration role: per-namespace storage for hostname/domainname plus namespace ownership/accounting. Risks: fallback `copy_utsname()` returns `old_ns` unless `CLONE_NEWUTS` is requested, then `ERR_PTR(-EINVAL)`; refcount helpers rely on `ns_ref_*`. Study notes: `user_ns` and `ucounts` tie UTS namespace creation to user-namespace limits.
