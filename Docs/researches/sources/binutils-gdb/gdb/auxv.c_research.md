# Research: sources/binutils-gdb/gdb/auxv.c

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/auxv.c`
- Purpose: AUXV acquisition, parsing, caching, printing, and `info auxv` command support.
- Important symbols: `procfs_xfer_auxv`, `ld_so_xfer_auxv`, `memory_xfer_auxv`, `generic_auxv_parse`, `default_auxv_parse`, `svr4_auxv_parse`, `target_read_auxv`, `target_auxv_search`, `default_print_auxv_entry`, and the per-inferior cache `auxv_info`.
- Dependencies: target transfer APIs, inferior/program-space registries, minimal-symbol lookup, built-in type info, memory readers/writers, ELF `AT_*` constants from `elf/common.h`, and observer hooks for cache invalidation.
- Integration role: `memory_xfer_auxv` is a target transfer helper for `TARGET_OBJECT_AUXV`; higher-level code uses cached `target_read_auxv()` and parser hooks from either `gdbarch` or `target_ops`. `info auxv` prints decoded entries through `gdbarch_print_auxv_entry`.
- Risks: `ld_so_xfer_auxv` depends on `_dl_auxv` symbol size/layout and relocated symbol accessibility; comments note PIE/valgrind limitations and fallback behavior. `auxv_all_objfiles_removed` compares `inf->pspace == current_program_space` rather than the `pspace` parameter, which is notable and worth checking in surrounding code. Parsing assumes pair layout with value-width alignment, with SVR4 needing distinct type width.
- Study notes: the file cleanly separates transport (`procfs` vs `_dl_auxv`), binary parsing, caching, and presentation. The attach-only preference for `_dl_auxv` is a deliberate startup-relocation tradeoff.
