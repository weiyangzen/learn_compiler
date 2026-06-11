# Research: sources/binutils-gdb/gold/script-c.h

Source group: `group-000442-779eca93b3a7`
Grouped report: `Docs/researches/groups/group-000442-779eca93b3a7_research.md`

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
