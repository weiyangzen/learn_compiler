# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_va.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_va.c`
- Purpose: exposes overlay stream resources as simple vmwgfx resources with user handles.
- Important symbols: `struct vmw_stream`, `vmw_stream_hw_destroy()`, `vmw_stream_init()`, `va_stream_func`, `vmw_stream_claim_ioctl()`, `vmw_stream_unref_ioctl()`, `vmw_user_stream_lookup()`.
- Dependencies/integration: depends on vmwgfx simple-resource framework plus overlay claim/unref helpers; it is a thin UAPI layer translating TTM object handles to actual overlay stream IDs.
- Risks/study notes: intentionally small surface area; most semantics live in the generic simple-resource helpers and overlay core. The important behavior is that user-visible handle and hardware `stream_id` differ, and lookup rewrites the caller’s ID to the real hardware stream.
