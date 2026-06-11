# Research: sources/bpf-next/drivers/of/overlay.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/overlay.c`
- Purpose: main live-tree overlay engine: unflatten overlay DTB, resolve fragments and symbols, build an `of_changeset`, apply/remove it, and notify listeners.
- Important symbols/config: `struct overlay_changeset`, `struct fragment`, `of_overlay_fdt_apply()`, `of_overlay_remove()`, `of_overlay_remove_all()`, `build_changeset*()`, `find_target()`, notifier registration APIs, corruption flags `DTSF_APPLY_FAIL/DTSF_REVERT_FAIL`.
- Dependencies/integration: coordinates with `of_resolve_phandles()`, changeset APIs, `of_mutex`, overlay-specific phandle mutex, IDR/list tracking, and live-tree `__symbols__` node semantics.
- Risks/study notes: overlay application is explicitly non-atomic if notifiers fail after partial success; removal is blocked unless the overlay is topmost and non-overlapping with later overlays; memory-leak warnings exist for properties applied onto non-overlay nodes because removal cannot free those allocations cleanly.
