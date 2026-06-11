## `sources/binutils-gdb/gold/sparc.cc`
Purpose: SPARC backend for `gold`, covering target recognition, ELF header adjustment, relocation scanning/application, GOT/PLT creation, TLS lowering, IFUNC handling, GC relocation processing, and final dynamic tag/symbol emission for 32-bit and 64-bit big-endian SPARC.

Important symbols/configuration:
- `Target_sparc<size, big_endian>` is the core target implementation, parameterized by word size and endianness.
- `Target::Target_info Target_sparc<32,true>::sparc_info` and `<64,true>::sparc_info` define ABI defaults such as dynamic linker path, default text address, page sizes, and entry symbol.
- `Output_data_plt_sparc` owns `.plt` and `.rela.plt` layout, with separate accounting for normal entries vs IFUNC entries.
- `Scan` class decides relocation side effects during symbol/reloc scan: GOT/PLT allocation, COPY reloc avoidance, TLS model selection, non-PIC diagnostics.
- `Relocate` class applies relocations and performs instruction rewriting for TLS optimizations and call relaxation.
- `Sparc_relocate_functions` encodes SPARC relocation bitfield semantics, including instruction-endian handling and split-field formats such as `WDISP16`, `WDISP10`, `OLO10`, TLS encodings, and unaligned relocations.
- Stateful members matter: `got_`, `plt_`, `rela_dyn_`, `rela_ifunc_`, `copy_relocs_`, `got_mod_index_offset_`, cached `tls_get_addr_sym_`, accumulated `elf_machine_`/`elf_flags_`, and deferred `register_syms_`.

Dependencies:
- Uses generic gold infrastructure from `reloc.h`, `target-reloc.h`, `layout.h`, `output.h`, `symtab.h`, `copy-relocs.h`, `tls.h`, `gc.h`, and `parameters.h`.
- Depends on SPARC ELF constants/types from `elfcpp.h` and `sparc.h`.
- Delegates bulk relocation traversal to gold templates like `gold::scan_relocs`, `gold::gc_process_relocs`, `gold::relocate_section`, and `gold::relocate_relocs`.

Integration role:
- Creates and orders `.got`, `.plt`, `.rela.dyn`, and `.rela.plt`; explicitly ensures `.rela.dyn` exists before `.rela.plt`.
- Handles ABI-sensitive symbol definitions like `_GLOBAL_OFFSET_TABLE_`, `_PROCEDURE_LINKAGE_TABLE_`, `__rela_iplt_start`, `__rela_iplt_end`, and SPARC register symbols via `DT_SPARC_REGISTER`.
- Implements SPARC-specific IFUNC policy: local/global IFUNCs may get PLT entries plus `R_SPARC_JMP_IREL` or `R_SPARC_IRELATIVE` relocs.
- Performs TLS model lowering (`GD`/`LDM`/`IE` to `LE` or `IE`) by rewriting instructions, not just values.

Risks:
- Extremely stateful relocation pipeline; correctness depends on scan-time side effects matching relocate-time assumptions.
- TLS rewriting is fragile: `ignore_gd_add_` and `reloc_adjust_addr_` coordinate multi-relocation instruction transformations and can misfire if instruction patterns differ.
- `check_non_pic` encodes a whitelist of dynamic relocations supported by glibc; backend behavior is tightly coupled to loader support.
- IFUNC and function-address equality rules are subtle; wrong PLT/GOT/dynsym choices can break pointer comparisons across DSOs.
- `do_write` for 64-bit extended PLT blocks is intricate and easy to regress.
- Endianness handling is subtle: instruction fields are always written big-endian even when target mode may be little-endian, and ELF flag validation is intentionally non-obvious.

Study notes:
- Read in this order: `Target_info` setup -> section creation (`got_section`, `make_plt_section`, `rela_*_section`) -> `Scan::local/global` -> `Relocate::relocate/relocate_tls` -> `relax_call` -> `do_finalize_sections`.
- Key backend policies live in scan phase, not relocation write phase.
- This file only instantiates `Target_selector_sparc<32,true>` and `<64,true>` in the prompt; little-endian support is prepared in helpers but not selected here.

## `sources/binutils-gdb/gold/stringpool.cc`
Purpose: implementation of gold’s deduplicating string pool, including canonical string storage, stable key assignment, optional ELF string-table suffix sharing, and output emission.

Important symbols/configuration:
- `Stringpool_template<Stringpool_char>` is the implementation for `char`, `char16_t`, and `char32_t`.
- Constructor enables suffix optimization only when options are valid, `-O2+` is active, and `addralign <= sizeof(Stringpool_char)`.
- `add_with_length` is the core insertion path: assigns a deterministic `Key`, deduplicates via hash table, optionally copies storage, and records future string-table offsets.
- `add_string` manages backing storage in `Stringdata` slabs, using a 1000-byte small-buffer chunk policy.
- `set_string_offsets` converts the pool into ELF-strtab offsets; in optimized mode it sorts reversed strings to reuse suffixes.
- `write_to_buffer` and `write` materialize the final string table.
- `reserve` is performance-sensitive and contains compatibility branches for different unordered-map implementations.

Dependencies:
- Uses `Output_file` from `output.h` for emission.
- Reads optimization settings via `parameters.h`.
- Relies on `stringpool.h` for data structures and on gold helpers like `gold::string_hash` and `align_address` via included headers.

Integration role:
- Serves as a common linker utility for symbol/string tables where canonical pointers, reproducible keys, and compact string-table layout matter.
- Separates “interning” from “final strtab layout”: callers may store keys while later asking for offsets after `set_string_offsets()`.

Risks:
- After `set_string_offsets()`, adding new strings is forbidden; code asserts rather than recovering.
- Manual slab management uses `new char[]` plus `reinterpret_cast`, so layout assumptions around `Stringdata` are low-level.
- Suffix optimization trades CPU for size and is intentionally disabled unless optimization is high enough.
- `copy=false` requires caller-owned string lifetime until canonical insertion completes; `copy=true` avoids that but uses a two-step lookup/insert flow.
- Alignment affects whether suffix sharing is legal; misreading `addralign_` can explain “missing” dedup wins.

Study notes:
- The main conceptual split is: deduplicate first, assign stable keys immediately, assign final offsets later.
- Offset 0 is optionally reserved for the empty string to match ELF `SHT_STRTAB` expectations.
- The reversed-string sort is the key size optimization: longer strings are laid out before suffix strings so the latter can point into the former.

## `sources/binutils-gdb/gold/stringpool.h`
Purpose: public declarations for gold’s string pool and its supporting chunked vector, with API contracts for interning, stable keys, string-table offset assignment, and output.

Important symbols/configuration:
- `string_length` is generic with a `char` specialization using `strlen`.
- `Chunked_vector<Element>` is a simple non-iterator container that stores large vectors in 8192-element chunks; it backs `Key -> offset` mapping.
- `Stringpool_template<Stringpool_char>` exposes:
  - `Key` for stable reproducible identifiers.
  - `set_no_zero_null()` to disable reserved offset 0.
  - `set_optimize()` to force suffix optimization.
  - `add`, `add_with_length`, `find`.
  - `set_string_offsets`, `get_offset*`, `get_strtab_size`, `write`, `write_to_buffer`, `print_stats`.
- Private internals worth noting:
  - `Hashkey` caches `string`, `length`, and precomputed `hash_code`.
  - `Stringpool_hash` hashes by cached `hash_code`.
  - `Stringpool_eq` compares hash, length, and string bytes.
  - `Key_to_offset` is a `Chunked_vector<section_offset_type>`.
  - `Stringdata` is the slab node storing canonical string bytes.

Dependencies:
- Requires standard containers `<string>`, `<list>`, `<vector>`.
- Uses gold types/macros not declared here, including `section_offset_type`, `section_size_type`, `Unordered_map`, `gold_assert`, and `Output_file`.

Integration role:
- Defines a reusable linker primitive for symbol names, section names, and wide-string merging.
- Provides deterministic key semantics across linker runs even when raw pointers are not reproducible.

Risks:
- Copy/assignment are deliberately disabled privately; ownership is manual and non-copyable.
- `get_offset_from_key` assumes `k` is in range and that offsets were already established.
- `set_no_zero_null()` must be called only before any insertion; it asserts on misuse.
- `Chunked_vector` optimizes allocation stability but is not STL-compatible beyond basic indexing/push/reserve.

Study notes:
- This header explains the design intent clearly: uniqueness by pointer identity, deterministic keys, optional copying, and suffix reuse in final strtab layout.
- Read alongside `stringpool.cc`; the header describes the invariants, while the `.cc` reveals the storage and optimization strategy.
