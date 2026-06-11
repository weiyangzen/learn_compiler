# Research: sources/bcc/tests/cc/test_c_api.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_c_api.cc`
- Purpose: large integration suite for the C API around process/module discovery, symbol resolution, debuginfo lookup, perf maps, `/proc/maps` parsing, namespace handling, and CPU enumeration.
- Important symbols/config: uses `bcc_procutils_*`, `bcc_resolve_symname`, `bcc_symcache_*`, `bcc_elf_get_buildid`, `_procfs_maps_each_module`, `_bcc_syms_find_module`, `__so_calc_global_addr`, `__so_calc_mod_offset`; `lazy_opt` enables lazy symbolization/debug-file lookup.
- Dependencies: ELF/dlopen APIs, mount/pid namespaces via `clone`, temporary files/dirs, Catch2, helper `cmd_scanf`, test archives and shared objects in `CMAKE_CURRENT_BINARY_DIR`.
- Integration role: this is the main ABI-facing regression suite for libbcc symbol/debuginfo behavior across host, child process, namespace, zip-archive, build-id, and perf-map cases.
- Risks/study notes: high environmental sensitivity (root-only kernel symbol iteration, namespace support, external tools like `nm`, `readelf`, `pgrep` semantics, timing via `sleep`); many tests assert behavior after process exit, so cache semantics matter.
