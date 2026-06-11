# Research: sources/bpf-next/drivers/edac/edac_mc.h

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_mc.h`
- Purpose and integration: public API and shared macros for the memory-controller EDAC core; low-level MC drivers include this to allocate/register controllers and report errors.
- Important symbols and dependencies: logging macros, `edac_mc_alloc()`, `edac_mc_add_mc_with_groups()`, `edac_mc_del_mc()`, `edac_mc_find_csrow_by_page()`, `edac_raw_mc_handle_error()`, `edac_mc_handle_error()`, and exported layer-name helpers; also exposes `edac_get_owner()` and memory-size conversion macros.
- Risks and study notes: the interface mixes modern layer-based addressing with legacy csrow/channel expectations, so callers must supply top/mid/low indices carefully or the core will produce misleading labels/counters; return-value conventions differ across APIs, so driver call sites need to follow each specific function rather than assuming uniform errno behavior.
