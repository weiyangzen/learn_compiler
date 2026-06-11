# Research: sources/elfutils/libdwfl/dwfl_build_id_find_debuginfo.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/dwfl_build_id_find_debuginfo.c`
Implements build-id-based separate debuginfo lookup for both main debug files and `gnu_debugaltlink` alternate files. Key flow is `dwfl_build_id_find_debuginfo()` calling `__libdwfl_open_by_build_id()` / `__libdwfl_open_mod_by_build_id()`, opening the file early, and validating its build-id before caching `mod->alt_elf` or `mod->debug.elf`. Integration role is a `find_debuginfo` callback path; risks/study points are the two modes (`mod->dw != NULL` vs not), ownership backdoors into module state, and explicit mismatch cleanup that clears returned filenames and resets `errno`.
