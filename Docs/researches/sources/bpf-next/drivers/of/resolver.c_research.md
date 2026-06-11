# Research: sources/bpf-next/drivers/of/resolver.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/resolver.c`
- Purpose: relocates overlay-local phandles and resolves overlay fixups against the live tree before overlay apply.
- Important symbols/config: `live_tree_max_phandle()`, `adjust_overlay_phandles()`, `adjust_local_phandle_references()`, `update_usages_of_a_phandle_reference()`, exported `of_resolve_phandles()`.
- Dependencies/integration: relies on detached overlay trees, live-tree `/__symbols__`, `__fixups__` and `__local_fixups__` overlay conventions, and `devtree_lock` for max-phandle scan.
- Risks/study notes: correctness depends on overlay being detached and symbol tables being present; fixup property encoding is path/property/offset strings, so malformed entries fail hard; phandle adjustment is recursive and rewrites both node fields and `phandle`/`linux,phandle` property payloads.
