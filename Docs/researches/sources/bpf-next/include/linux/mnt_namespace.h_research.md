# Research: sources/bpf-next/include/linux/mnt_namespace.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mnt_namespace.h`
- Minimal mount-namespace API surface: namespace cloning, refcount release, conversion to `ns_common`, and exported `/proc/*mount*` file operations.
- Important symbols: `copy_mnt_ns()`, `put_mnt_ns()`, `from_mnt_ns()`, `init_mnt_ns`, and `DEFINE_FREE(put_mnt_ns, ...)` for scoped cleanup.
- Integration role: namespace management code and procfs mount views include this rather than the full internal namespace implementation.
- Risks/study notes: almost all behavior is opaque here; lifetime is the main contract. `IS_ERR_OR_NULL` handling in the cleanup macro suggests callers may receive ERR_PTR namespaces.
