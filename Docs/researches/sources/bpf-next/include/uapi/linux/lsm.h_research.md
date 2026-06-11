# Research: sources/bpf-next/include/uapi/linux/lsm.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/lsm.h`
- Purpose: generic userspace API building block for Linux Security Modules to exchange or query security contexts/attributes.
- Important symbols: `struct lsm_ctx`, `LSM_ID_*`, `LSM_ATTR_*`, `LSM_FLAG_SINGLE`.
- Dependencies/configuration: uses flexible-array member with `__counted_by(ctx_len)` and relies on `linux/unistd.h`/type headers for syscall-facing layout.
- Integration role: provides a common typed envelope so multiple LSMs can expose context-like values without each inventing a separate struct format.
- Risks: `ctx` interpretation is LSM-specific and may be string or binary; callers must honor `len`/`ctx_len` exactly and zero flags unless the targeted LSM defines them.
- Study notes: understand this as an extensible carrier format plus global ID registry, not as a policy language.
