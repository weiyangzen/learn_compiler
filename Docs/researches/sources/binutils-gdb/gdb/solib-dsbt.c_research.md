# Research: sources/binutils-gdb/gdb/solib-dsbt.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-dsbt.c`
- Purpose: shared-library handling for TI C6X DSBT executables, including main executable relocation, link-map traversal, and runtime-loader breakpoint installation.
- Main implementation type is `dsbt_solib_ops : solib_ops`; factory is `make_dsbt_solib_ops`.
- ABI-specific data structures mirror target memory layouts: `ext_elf32_dsbt_loadmap`/`int_elf32_dsbt_loadmap`, `dbst_ext_link_map`, and `lm_info_dsbt`. These are binary-tooling critical because they decode loader-owned relocation metadata directly from target memory.
- Per-program-space cache is `dsbt_info`, storing the relocated main executable info, initial exec/interpreter loadmaps, cached `lm_base`, main link-map address, and interpreter text/PLT bounds.
- `decode_loadmap`, `fetch_loadmap`, and `displacement_from_map` are the core relocation helpers; `dsbt_relocate_main_executable` uses them to compute per-section offsets and call `objfile_relocate`.
- `lm_base` finds the DSBT link-map chain using `_GLOBAL_OFFSET_TABLE_ + GOT_MODULE_OFFSET` or `DT_PLTGOT`, then dereferences target memory to find the first `link_map`.
- `current_sos` walks the target’s `link_map` chain, skips DSBT index 0 (main executable), fetches each module’s loadmap and pathname, and creates `solib` nodes with `lm_info_dsbt`.
- `enable_break` opens the interpreter from `.interp`, relocates its `.text`/`.plt` ranges, finds `_dl_debug_state`, relocates it via the interpreter loadmap, and installs a solib-event breakpoint.
- `create_inferior_hook` performs the two required bootstraps: relocate main executable first, then enable runtime-loader breakpoints.
- Configuration: maintenance variable `solib-dsbt` toggles internal debug prints; displayed through `show_dsbt_debug`.
- Risks: `dsbt_get_initial_loadmaps` appears to read `"exec"` twice when fetching exec/interpreter loadmaps, which is suspicious from the visible code alone; this path is highly target-format-sensitive and prone to break if loader structs diverge.
- Study notes: this file is structurally close to other FDPIC solib handlers, but the DSBT-specific GOT/link-map conventions are the key difference to internalize.
