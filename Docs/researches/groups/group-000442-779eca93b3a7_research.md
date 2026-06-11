## `sources/binutils-gdb/gold/s390.cc`
Purpose: gold’s S/390 target backend for ELF big-endian 32-bit and 64-bit links. The visible code covers target registration, GOT/PLT creation and writing, relocation scanning/application, TLS optimization/relaxation, dynamic relocation emission, IFUNC handling, incremental-link bookkeeping, `.eh_frame` generation for PLT, and split-stack call-site rewriting.

Important symbols/configuration:
- `Target_s390<size>` is the main target class, instantiated for `32` and `64` via `Target_selector_s390`.
- `Target_s390<32>::s390_info` and `<64>::s390_info` define ABI-facing target properties such as `dynamic_linker`, default text address, page sizes, endianness, and unwind section type.
- `Output_data_got_plt_s390<size>` writes the reserved GOT/PLT prefix; first entry points at `.dynamic`, next two are zeroed.
- `Output_data_plt_s390<size>` owns `.plt` contents and `.rela.plt`, including special handling for `STT_GNU_IFUNC`/`R_390_IRELATIVE`.
- `S390_relocate_functions<size>` centralizes field encoders and overflow checks for S/390 relocation formats like `rela12`, `rela20`, `pcrela*DBL`.
- `Target_s390::Scan` classifies relocations, decides when GOT/PLT/dynamic relocs are needed, and performs TLS model setup.
- `Target_s390::Relocate` applies relocations and performs TLS instruction-sequence rewriting (`GD->IE`, `GD->LE`, `LD->LE`, `IE->LE`).
- Configuration is driven heavily by `parameters->options()`: PIC/shared/executable/static mode, `-z now`, `combreloc`, incremental update, linker-generated unwind info, split-stack adjust size.

Dependencies:
- Deeply coupled to gold internals: `Layout`, `Symbol_table`, `Output_data_*`, `Copy_relocs`, `Reloc_section`, `tls`, `gc`, `icf`, and ELF helpers from `elfcpp`.
- ABI constants and relocation enums come from `elfcpp`/`s390.h`.
- Uses generic gold driver hooks such as `scan_relocs`, `relocate_section`, `gc_process_relocs`, `relocate_relocs`, and `apply_relocation`.

Integration role:
- Supplies the architecture-specific implementation required by gold’s generic linker pipeline.
- Creates and orders `.got`, `.plt`, `.rela.dyn`, and `.rela.plt` correctly for S/390 semantics, including the note that S/390 output uses a unified `.got` rather than separate `.got`/`.got.plt`.
- Ensures function pointer equality rules for IFUNC/shared-library cases by steering some references through PLT addresses and `do_dynsym_value`.
- Supports incremental linking by reserving GOT/PLT slots and rebuilding associated dynamic relocations.
- Supports safe ICF by identifying relocation kinds that may imply function-pointer taking.
- Adjusts `-fsplit-stack` prologues when calling non-split functions by pattern-matching emitted instruction sequences.

Risks:
- Multiple places depend on exact instruction encodings and offsets; TLS relaxations and split-stack rewriting are brittle if compiler codegen changes.
- There is an explicit FIXME in `Output_data_plt_s390::add_entry` for incremental-update behavior with `IRELATIVE`, suggesting a known correctness risk.
- Several paths assume RELA-only input; `SHT_REL` is rejected.
- Overflow handling is architecture-format-specific and subtle, especially for DBL-scaled PC-relative relocations and 32-bit sign edge cases.
- IFUNC behavior is spread across scan, GOT/PLT allocation, dynsym value selection, and relocation emission, so regressions can easily affect lazy binding or function-address comparisons.
- Split-stack matcher code has some suspicious post-increment reads (e.g. `ss_match_l` stores `*guard_reg = view[*offset + 1] >> 4 & 0xf` after incrementing `*offset`), worth validating carefully in surrounding context.

Study notes:
- Read this file in layers: first `Target_info` and section-creation methods, then `Scan`, then `Relocate`, then the binary patching helpers.
- The key architectural split is scan-time resource planning vs relocate-time patching.
- For TLS, track `optimize_tls_reloc()` first; most later complexity is just implementing its chosen transition.
- For PLT/GOT, note the two classes of PLT entries: normal jump-slot entries and trailing `IRELATIVE` entries with separate GOT space and relocation ordering.
- The embedded instruction templates are ABI-critical data, not incidental constants.

## `sources/binutils-gdb/gold/script-c.h`
Purpose: C-compatible interface layer between gold’s linker-script Bison parser and the C++ linker-script implementation. It defines parser-facing structs/enums plus the callback/function surface the generated parser and lexer use.

Important symbols/configuration:
- `Parser_string` is the parser token/string carrier: `const char* value`, `size_t length`.
- `Expression_ptr` is a C/C++ bridge typedef: `Expression*` in C++, `void*` in C, explicitly relying on pointer-layout equivalence.
- Script metadata enums:
  - `Script_section_type` for output-section attributes like `NOLOAD`, `DSECT`, `COPY`, `INFO`, `OVERLAY`.
  - `Section_constraint` for `ONLY_IF_RO`, `ONLY_IF_RW`, `SPECIAL`.
  - `Sort_wildcard` for linker-script wildcard sorting strategies.
- Parser data structs:
  - `Parser_output_section_header`
  - `Parser_output_section_trailer`
  - `Wildcard_section`
  - `Wildcard_sections`
  - `Input_section_spec`
  - `Phdr_info`
- C/C++ dual-use collection typedefs:
  - `String_list_ptr` for `std::vector<std::string>*`
  - `String_sort_list_ptr` for `std::vector<Wildcard_section>*`
- External parser/lexer interface:
  - `yyparse`, `yylex`, `yyerror`, `#include "yyscript.h"`.

Dependencies:
- On the C++ side it depends on `std::vector`, `std::string`, and a forward-declared `gold::Expression`.
- On the parser side it depends on Bison-generated `yyscript.h` and `YYSTYPE`.
- Many declarations expose opaque types only by forward declaration: `Version_dependency_list`, `Version_expression_list`, `Version_tree`.

Integration role:
- Establishes a stable ABI-like contract between generated C parser code and gold’s C++ implementation without forcing the parser to understand C++ classes/templates.
- Declares all parser callbacks for script statements: file/library/group handling, `ENTRY`, `OUTPUT_FORMAT`, `SEARCH_DIR`, `SECTIONS`, output-section construction, fill/data directives, memory regions, PHDRs, version scripts, and expression construction.
- Expression-builder functions form the parser’s AST factory surface; parser actions return `Expression_ptr` rather than concrete C++ types.
- Namespace/`extern "C"` arrangement keeps structure layout compatible while allowing C++ ownership on the implementation side.

Risks:
- The design explicitly relies on “all pointers look alike” for `Expression_ptr`, `String_list_ptr`, and `String_sort_list_ptr`; portable enough for supported platforms, but still a type-punning boundary.
- Memory ownership is not documented in this header; parser-produced vectors/expressions must be managed correctly in implementation code.
- Because the header is shared across generated parser code and C++ runtime, seemingly small signature or layout changes are high-risk compatibility changes.
- `script_include_directive(int, void*, ...)` has a less self-describing signature than most functions; callers/implementers must agree on that first integer’s meaning externally.

Study notes:
- This is interface definition, not behavior; understanding actual script semantics requires the corresponding implementation files and grammar.
- The header cleanly separates three concerns: parser token/value carriers, output-section/wildcard/program-header metadata, and callback APIs.
- For code reading, group functions by script domain: input commands, section-building, memory/PHDR, expressions, version scripts.
- The most important architectural fact is that linker-script parsing is implemented as generated C code driving a C-compatible façade over C++ objects.
