# Research: sources/binutils-gdb/gas/ecoff.c

Source group: `group-000209-4a0ea0469bdb`
Grouped report: `Docs/researches/groups/group-000209-4a0ea0469bdb_research.md`

## `sources/binutils-gdb/gas/ecoff.c`
- Purpose: full ECOFF debug-info implementation for GAS when `ECOFF_DEBUGGING` is enabled. It parses ECOFF/COFF/stabs directives, tracks per-file/per-procedure debug state, and serializes local symbols, aux entries, line tables, PDRs, and FDRs into the ECOFF binary layout.
- Important symbols/configuration: `efdr_t` is the per-source-file accumulator; `localsym_t`, `proc_t`, `aux_t`, `tag_t`, `type_info_t`, and `lineno_list_t` model the debug graph. `map_coff_types`, `map_coff_storage`, and `map_coff_sym_type` translate COFF encodings into ECOFF enums. `PAGE_SIZE`, `MAX_CLUSTER_PAGES`, and the custom `varray_t`/page allocator dominate storage behavior.
- Dependencies: relies on GAS core state (`symbolS`, `fragS`, sections, listing hooks, parser helpers), COFF/ECOFF ABI structs and swap hooks (`FDR`, `PDR`, `EXTR`, `HDRR`, `AUXU`, `struct ecoff_debug_swap`), BFD section/VMA helpers, and string hash helpers (`str_htab_create`, `str_hash_find/insert`).
- Integration role: object-format glue. Front-end hooks like `ecoff_read_begin_hook`, `ecoff_symbol_new_hook`, directive handlers (`ecoff_directive_*`), and `ecoff_stab` collect info during parsing; `ecoff_build_debug` emits the final packed debug blob and `ecoff_setup_ext` hands external-symbol debug state to the backend.
- Risks: highly stateful globals (`cur_file_ptr`, `cur_proc_ptr`, tag stacks, pending `.loc`s) make ordering bugs easy. File merging is intentionally crippled when line info exists (`fMerge = 0`). String storage hard-fails when a string reaches page size. Type hashing is subtle and disabled for many cases. The line-table encoder and function/block end patching depend on exact symbol sequencing.
- Study notes: start with `ecoff_build_debug`, then read backwards through `ecoff_build_symbols`, `ecoff_build_aux`, `add_ecoff_symbol`, `add_aux_sym_tir`, and `add_file`. The directive handlers mostly just populate `coff_*` temporaries or current-file/proc state; the real semantics land in `add_ecoff_symbol` and the final build pass.
