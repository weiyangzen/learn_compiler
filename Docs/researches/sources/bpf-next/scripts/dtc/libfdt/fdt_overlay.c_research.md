# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_overlay.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_overlay.c`
- Purpose: full libfdt overlay engine, handling phandle relocation, fixups, conflict avoidance, merge, and symbol propagation.
- Important symbols/config: major phases are `overlay_adjust_local_phandles()`, `overlay_update_local_references()`, `overlay_fixup_phandles()`, `overlay_prevent_phandle_overwrite()`, `overlay_merge()`, and `overlay_symbol_update()`; fragment targeting uses `target` or `target-path`.
- Dependencies/integration: deeply uses libfdt traversal, read/write property APIs, `__fixups__`, `__local_fixups__`, and `__symbols__` conventions produced by dtc `-@`.
- Risks: overlay and base blobs may both be deliberately invalidated (`magic = ~0`) on failure; fixup parsing is strict and format-sensitive; phandle collision handling is nontrivial and recursive.
- Study notes: overwrite prevention is a distinct phase from simple delta-shifting, ensuring preexisting base phandles are preserved when overlay nodes land on existing subtrees.
