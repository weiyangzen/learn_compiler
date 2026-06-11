# Research: sources/elfutils/libdwfl/dwfl_module_build_id.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/dwfl_module_build_id.c`
Caches and reports a module build-id, with versioned ABI compatibility. Important logic is `__libdwfl_find_build_id()` plus `dwfl_module_build_id()` negative-result caching (`build_id_len = -1`) and compatibility shim `_compat_vaddr_at_end_...`. Integration role is authoritative build-id retrieval for lookup/validation paths; study note is that the stored `vaddr` is bias-adjusted for main-file use, but compatibility ABI used a different convention.
