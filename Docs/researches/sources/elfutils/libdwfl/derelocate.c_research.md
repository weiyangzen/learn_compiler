# Research: sources/elfutils/libdwfl/derelocate.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/derelocate.c`
Provides reverse-relocation helpers so debug-derived addresses can be mapped back to relocatable-section-relative addresses and sections. Core symbols are `cache_sections()`, `find_section()`, `dwfl_module_relocations()`, `dwfl_module_relocation_info()`, `dwfl_module_relocate_address()`, and `dwfl_module_address_section()`; it depends on ELF section scanning, relocation application helpers, and module type (`ET_REL`/`ET_DYN`/`ET_EXEC`). Integration role is validation/address-section lookup for relocatable objects; risks/study points are the cached sorted section ranges, inclusive end handling, deferred relocation of target sections on first access, and dependence on callbacks for relocatable section addresses.
