# Research: sources/bpf-next/include/linux/iova_bitmap.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/iova_bitmap.h`
Purpose: public interface for an IOVA bitmap helper, apparently used by IOMMUFD paths to track/set page-granular IOVA ranges and iterate marked spans. Key symbols: opaque `struct iova_bitmap`, callback type `iova_bitmap_fn_t`, and the allocate/free/for_each/set API; `iova_bitmap_alloc()` also accepts `u64 __user *data`, so the object is tied to userspace-provided bitmap storage or export. Dependencies/config: gated by `CONFIG_IOMMUFD_DRIVER`; when disabled, the header provides stubs returning `NULL`/`-EOPNOTSUPP`/no-op, so callers must handle feature absence explicitly. Risks/study notes: all semantics are in the unseen implementation, but the API shape suggests page-size/range alignment matters and NULL-safe cleanup is expected.
