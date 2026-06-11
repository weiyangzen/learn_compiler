# Research: sources/binutils-gdb/binutils/resbin.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/resbin.c`
- Purpose: central codec between raw Windows resource binary blobs and `windres`’ internal `rc_res_resource` graph, in both directions.
- Important symbols: top-level dispatchers `bin_to_res()` and `res_to_bin()`, shared string/id helpers `get_unicode()`, `get_resid()`, version helper `get_version_header()`, plus per-type parsers/serializers for menus, dialogs, string tables, version info, toolbar, cursor/icon groups, rcdata, and generic blobs.
- Dependencies: `windres.h` resource model, endian-aware `windres_get_*`/`windres_put_*`, allocation helpers `res_alloc()`/`reswr_alloc()`, and `set_windres_bfd_content()`.
- Integration role: shared serialization layer used by `.res` IO (`resres.c`), PE/COFF `.rsrc` IO (`rescoff.c`), and RC text handling indirectly through the common resource structures.
- Risks and study notes: many parsed resources keep pointers into the original input buffer rather than deep-copying payloads, so lifetime of the source blob matters; parsing is defensive in many places, with explicit fuzz-hardening for `MENUEX` length rounding; toolbar list construction is O(n²); version parsing is strict about fixed signatures/layout and assumes ASCII keys encoded as UTF-16.
