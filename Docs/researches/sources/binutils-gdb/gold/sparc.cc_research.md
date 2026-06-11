# Research: sources/binutils-gdb/gold/sparc.cc

Source group: `group-000444-ad15f161614f`
Grouped report: `Docs/researches/groups/group-000444-ad15f161614f_research.md`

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
