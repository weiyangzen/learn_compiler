# Research: sources/binutils-gdb/gdb/solib-darwin.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-darwin.c`
- Purpose: Darwin/Mach-O shared-library support, with dyld image-list discovery, PIE rebasing, solib-event breakpoint setup, and fat-binary BFD handling.
- Main implementation type is `darwin_solib_ops : solib_ops`; factory is `make_darwin_solib_ops`.
- Per-program-space state is `darwin_info`, storing `all_image_addr` plus cached `gdb_dyld_all_image_infos`; it is keyed via `registry<program_space>::key`.
- Solib discovery reads `dyld_all_image_infos` either from `TARGET_OBJECT_DARWIN_DYLD_INFO` or by locating `_dyld_all_image_infos` in dyld at process startup; `darwin_load_image_infos` decodes the target-side struct.
- `current_sos` iterates dyld image entries in inferior memory, validates Mach-O headers, skips the executable image, reads path strings, and emits `solib` entries carrying `lm_info_darwin(load_addr)`.
- `create_inferior_hook` handles several jobs: find dyld metadata, validate supported dyld versions, relocate the main executable for PIE, and set the dyld notifier breakpoint with special handling when dyld has not yet relocated itself.
- `relocate_section_addresses` is simple image-base rebasing: add `lm_addr` to section bounds and track `so.addr_low/high` for display.
- `bfd_open` uses `solib_find`, opens the file, extracts the correct architecture from Mach-O fat binaries via `gdb_bfd_mach_o_fat_extract`, and normalizes the returned filename.
- Dependencies are strong on Mach-O/BFD internals (`bfd_mach_o_lookup_command`, Mach-O headers, fat extraction), target memory reads, and per-thread register state for initial dyld location.
- Risks: startup handling is timing-sensitive; if stopped before dyld initialization, some addresses are guessed/reconstructed and may be wrong on unusual loaders or remote targets.
- Study notes: separate the two discovery modes mentally: “remote object gives dyld info directly” versus “inferior is at dyld entry and GDB reverse-engineers dyld base/symbols”.
