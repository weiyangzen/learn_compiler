# Research: sources/binutils-gdb/gdb/solib-frv.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-frv.c`
- Purpose: FR-V FDPIC shared-library support, covering loadmap decoding, executable relocation, runtime-loader breakpoint setup, GOT discovery, and canonical function-descriptor lookup.
- Main implementation type is `frv_solib_ops : solib_ops`; factory is `make_frv_solib_ops`.
- ABI-relevant structures decode target memory directly: `ext_elf32_fdpic_loadmap`, `int_elf32_fdpic_loadmap`, `ext_link_map`, and `lm_info_frv`; `lm_info_frv` also caches dynamic symbols/relocations for descriptor resolution.
- Global/static cache is used instead of per-pspace storage: `main_executable_lm_info`, `lm_base_cache`, `main_lm_addr`, `interp_*_sect_*`, and `enable_break2_done`. This is an older style and less isolated than newer registry-based code.
- `fetch_loadmap`, `displacement_from_map`, and `frv_relocate_main_executable` provide the relocation pipeline; the executable is relocated by recomputing section offsets from the FDPIC loadmap.
- `current_sos` traverses the runtime linker `link_map` via `_GLOBAL_OFFSET_TABLE_ + 8`, skips the main executable by comparing GOT values, and constructs `solib` entries containing loadmap, GOT value, and link-map address.
- There are two breakpoint strategies: `enable_break` sets an entry-point breakpoint as an initial fallback, while `enable_break2` inspects the interpreter, finds `_dl_debug_addr`, follows `r_debug.r_brk`, resolves a function descriptor entry point, and installs a precise solib-event breakpoint.
- FDPIC-specific exported helpers are substantial: `frv_fdpic_find_global_pointer`, `frv_fdpic_find_canonical_descriptor`, and `frv_fetch_objfile_link_map`; these are used to recover GOT values, canonical descriptors, and TLS-relevant link-map addresses.
- The descriptor search scans dynamic relocations for `R_FRV_FUNCDESC`, then dereferences GOT entries in the inferior to validate matching entry point and GOT value.
- Risks: heavy use of process-global state, multiple low-level memory dereferences, and dynamic relocation caching make this code fragile under multiple inferiors or unusual loader states.
- Study notes: the two hard parts are FDPIC relocation semantics and FR-V function descriptors; understanding `find_canonical_descriptor_in_load_object` is key for ABI-level debugging support.
