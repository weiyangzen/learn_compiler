# Research: sources/binutils-gdb/gdb/solib-svr4.c

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/solib-svr4.c`

- Purpose: SVR4/ELF shared-library backend for GDB. It discovers loaded DSOs, tracks load/unload events, relocates shared objects and PIE executables, manages linker namespaces, and supports both classic `r_debug`/`link_map` walking and a newer probe-based interface.
- Important symbols/configuration:
  - `solib_break_names`, `bkpt_names`, `main_name_list`: fallback symbol names for loader-event and startup breakpoints.
  - `probe_info[]` / `probe_action`: named rtld probes mapped to actions (`DO_NOTHING`, `FULL_RELOAD`, `UPDATE_OR_RELOAD`).
  - `lm_info_svr4`: per-solib runtime metadata copied from inferior `link_map`.
  - `svr4_info`: per-`program_space` cache for default `r_debug`, loader offsets, namespace maps, probe table, TLS slot tracking.
  - `read_program_header`, `scan_dyntag_auxv`, `locate_default_debug_base`: derive runtime loader structures from AUXV and ELF dynamic tags.
  - `current_sos_direct`, `read_so_list`, `update_incremental`, `update_full`: main library enumeration/update paths.
  - `enable_break`, `create_event_breakpoints`, `handle_event`: set and process loader breakpoints/probes.
  - `svr4_exec_displacement`, `svr4_relocate_main_executable`: PIE displacement detection/relocation.
  - `musl_link_map_to_tls_module_id`, `glibc_link_map_to_tls_module_id`, `tls_maybe_fill_slot`, `tls_maybe_erase_slot`: TLS module-id mapping support.
  - `ilp32_svr4_solib_ops::fetch_link_map_offsets` and `lp64_svr4_solib_ops::fetch_link_map_offsets`: ABI-specific `r_debug`/`link_map` layouts.
- Dependencies:
  - ELF/BFD internals: `.dynamic`, `.interp`, program headers, `Elf*_External_*`, `elf_tdata`, backend min page size.
  - Runtime target services: memory reads, AUXV access, current inferior/arch, breakpoints, observers, XML qXfer library lists, probes.
  - Core solib framework from `solib.h` and symbol/object-file loading infrastructure.
- Integration role:
  - Concrete `solib_ops` for SVR4-like systems; selected per-architecture via `set_solib_svr4_ops`, `make_svr4_ilp32_solib_ops`, `make_svr4_lp64_solib_ops`.
  - Feeds `solib.c` with current solib lists and relocation info.
  - Registers observers for `free_objfile`, `solib_loaded`, `solib_unloaded`.
  - Exposes namespace-aware iteration/search order for symbol lookup, including `DT_SYMBOLIC` handling within a namespace.
- Risks:
  - Heavy dependence on exact ABI offsets and ELF layout; wrong `link_map_offsets` or target quirks can silently misidentify libraries.
  - Many heuristics for prelink/PIE/vDSO/dynamic linker discovery; mismatched binaries, stripped rtld, or stale auxv/core data can degrade correctness.
  - Probe interface falls back if argument decoding or probe set is incomplete; behavior differs across glibc/early probe variants.
  - TLS slot tracking for glibc is explicitly version/implementation-specific and reconstructs state indirectly.
  - Namespace identity uses `r_debug[_ext]` addresses and special namespace `0`; old stubs/XML may blur namespace boundaries.
- Study notes:
  - The file’s structure is: locate loader state -> enumerate solibs -> relocate them -> track updates via breakpoints/probes -> expose namespace/TLS helpers.
  - The strongest ABI surface is `r_debug`/`link_map` offset tables plus XML `library-list-svr4` parsing.
  - `same()` is stricter than name equality: it also checks load address and namespace/debug-base identity.
