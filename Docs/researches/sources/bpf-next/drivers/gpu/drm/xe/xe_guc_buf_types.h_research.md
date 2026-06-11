# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_buf_types.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_buf_types.h`
- Tiny type header defining opaque-looking wrappers `struct xe_guc_buf_cache` and `struct xe_guc_buf`.
- Both structs intentionally expose only internal allocator handles (`sam`, `sa`), keeping higher layers on the helper API.
- Integration role is purely structural; useful mainly to understand what the buffer helpers own.
