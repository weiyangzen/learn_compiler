## `sources/binutils-gdb/gold/script-sections.cc`
- Purpose: implements most of gold’s linker-script `SECTIONS`/`MEMORY`/`PHDRS` execution model: output-section creation, input-section matching/sorting, dot-address evaluation, orphan placement, memory-region assignment, and segment construction.
- Important symbols:
  `Memory_region` tracks region origin/length, compatibility flags, a single shared current offset for VMA/LMA placement, and explicit section-to-region bindings.
  `Orphan_section_placement` reproduces GNU ld-like placement heuristics for unmapped sections using named anchor points like `.text`, `.rodata`, `.data`, `.bss`, relocation, TLS, and nonalloc/debug areas.
  `Sections_element` / `Output_section_element` are polymorphic script AST executors; concrete subclasses cover symbol assignments, dot assignments, assertions, fill directives, raw data emitters, and input section specs.
  `Output_section_definition` is the main per-output-section state machine: it stores script header/trailer attributes, contained elements, evaluated VMA/LMA/alignment, relro state, and the backing `Output_section*`.
  `Orphan_output_section` is a synthetic `Sections_element` wrapper inserted into the script element list so orphaned `Output_section`s participate in normal address/segment layout.
  `Phdrs_element` models one `PHDRS` entry and later materializes an `Output_segment`.
- Dependencies/configuration: heavily coupled to `Expression` evaluation, `Layout`, `Output_section`, `Output_segment`, `Symbol_table`, `parameters->options()`, ELF constants from `elfcpp`, and parser structs from `script-c.h`. Endianness, target word size, page size, `-Ttext/-Tdata/-Tbss`, `--section-start`, relocatable mode, `--section-ordering-file`, orphan handling, and NOLOAD/RELRO all affect behavior here.
- Integration role: this file is the execution backend behind parser callbacks in `script.cc`. `Script_sections` accumulates parsed script elements, then `create_sections`, `finalize_symbols`, `set_section_addresses`, and `create_segments` drive actual linker layout and segment emission.
- Risks:
  memory ownership is raw-pointer based throughout (`new` without visible destruction here), so lifecycle depends on broader gold object ownership.
  `Memory_region` keeps one offset for both VMA and LMA explicitly for GNU ld compatibility; that can be surprising when reasoning about split load/run placement.
  section matching uses `fnmatch` and compressed-debug-name normalization; pattern precedence and mixed sorted/unsorted wildcard bins intentionally mimic GNU ld only partially in edge cases.
  `Sort_output_sections::operator()` has a suspicious NOLOAD tie-break (`return true` in both asymmetric branches), which is not a strict weak ordering and may be a latent sorting bug.
  several features are acknowledged but unsupported or partially implemented (`SPECIAL`, some script section types, arbitrary-length fill values, some GNU ld corner cases).
- Study notes: follow the lifecycle in this order for understanding: parser builds `Script_sections` -> `Output_section_definition::create_sections` -> `finalize_symbols` computes symbol/dot values -> `set_section_addresses` resolves VMA/LMA/fill/input-section attachment -> `create_segments` or `create_segments_from_phdrs_clause` builds ELF segments. The `Output_section_element_input::set_section_addresses` path is the core of wildcard matching, sorting, padding, and section attachment.

## `sources/binutils-gdb/gold/script-sections.h`
- Purpose: declares `Script_sections`, the central container/executor for linker-script section layout state, plus public enums for logical section types and memory-region attributes.
- Important symbols:
  `Script_sections::Sections_elements` is a `std::list` specifically so orphan markers can be inserted mid-sequence.
  `Section_type` abstracts parser section keywords into gold semantics: `ST_NONE`, `ST_NOLOAD`, `ST_NOALLOC`.
  public methods expose the full script pipeline: start/finish `SECTIONS`, add assignments/assertions/data/fill/input specs, mark relro boundaries, map input sections, place orphans, assign addresses, manage `PHDRS`, query output-section info, and manage `MEMORY` regions.
  memory attribute bitmask constants (`MEM_EXECUTABLE`, `MEM_WRITEABLE`, `MEM_READABLE`, `MEM_ALLOCATABLE`, `MEM_INITIALIZED`) are shared with parser helpers in `script.cc`.
- Dependencies/configuration: depends on parser-side structs (`Parser_output_section_header`, `Input_section_spec`), linker core types (`Layout`, `Symbol_table`, `Output_section`, `Output_segment`, `Output_data`), and forward declarations for implementation classes defined in `script-sections.cc`.
- Integration role: this header is the contract between parsing (`script.cc`/bison helpers), generic script state (`Script_options` in `script.h`), and the layout engine. Most script-related linker operations flow through this interface.
- Risks: the API exposes many phase-sensitive mutators with implicit ordering requirements; misuse outside the expected parse/layout phases could corrupt internal state. Raw owning pointers in private vectors/lists imply non-obvious ownership.
- Study notes: use this header as the map of the script-layout subsystem. The private helpers show the two segment-building modes clearly: automatic segment synthesis vs explicit `PHDRS`-driven attachment.

## `sources/binutils-gdb/gold/script.cc`
- Purpose: implements linker-script front-end logic: lexical analysis, parser glue, script-file loading, symbol assignment/assertion execution outside `SECTIONS`, version-script processing, and C-callable hooks used by the bison parser.
- Important symbols:
  `Token` and `Lex` implement script tokenization with multiple modes: `LINKER_SCRIPT`, `EXPRESSION`, `VERSION_SCRIPT`, `DYNAMIC_LIST`. The lexer handles comments, quoted strings, integer suffixes (`K`/`M`), wildcard-ish names, and operator tokenization.
  `Symbol_assignment` owns deferred symbol definition semantics, including `--defsym`, `PROVIDE`, `HIDDEN`, dot-aware finalization, and “set only if absolute” updates during section layout.
  `Script_assertion` wraps `ASSERT(...)`.
  `Parser_closure` is the parser context object carrying filename, position-dependent options, group state, sysroot awareness, `Command_line*`, `Script_options*`, lexer mode stacks, version-script language stack, discovered input files, and incremental-link script info.
  `Keyword_to_parsecode` plus static keyword tables map lexer strings to parser tokens for normal scripts, version scripts, and dynamic lists.
  `Version_script_info` builds fast lookup tables for exact/glob version matches, including demangling-aware matching for C++/Java via `Lazy_demangler`.
  `read_input_script`, `read_commandline_script`, `read_version_script`, and `read_dynamic_list` are the file-level entry points.
- Dependencies/configuration: integrates with `yyparse`/`yylex`/`yyerror`, `Command_line`, `General_options`, `Dirsearch`, `Input_file`, `Read_symbols`, `Layout`, `Symbol_table`, demangling (`cplus_demangle`), `fnmatch`, and target selection via `OUTPUT_FORMAT`/`TARGET`.
- Integration role: this is the bridge from raw script text to populated `Script_options`/`Script_sections`/`Version_script_info`. The extern `"C"` helpers are effectively the parser action API, and many of them just forward into `Script_sections` or `Script_options`.
- Risks:
  lexer rules are intentionally permissive and mode-dependent; subtle spacing changes can alter tokenization, especially around names vs operators.
  `script_parse_option` intentionally leaks `strndup` memory because downstream option parsing may retain pointers.
  `read_script_file`/include handling executes scripts immediately and mutates command-line/script state during parse, so ordering matters.
  version matching deliberately differs from GNU ld in some ambiguous cases for performance; compatibility is approximate, not exact.
  parser helpers often clear “skip incompatible target” state once side effects happen, which matters for scripts that contain `OUTPUT_FORMAT`.
- Study notes: the cleanest read order is `Lex` -> `Parser_closure` -> `Script_options` methods -> extern parser hooks near the bottom. For version scripts, focus on `Version_script_info::build_lookup_tables` and `get_symbol_version`; that is the key runtime behavior after parsing.

## `sources/binutils-gdb/gold/script.h`
- Purpose: public declarations for the script subsystem: expression evaluation, version-script state, symbol assignments/assertions, script-wide options/state, and script-reading entry points.
- Important symbols:
  `Expression` is the abstract base for linker-script expressions, with `eval`, `eval_with_dot`, and `eval_maybe_dot` exposing the core “absolute vs section-relative vs dot-aware” evaluation API used throughout layout.
  `Version_script_info` is the retained versioning model with finalize/build/lookup/query APIs and internal exact/glob match structures.
  `Symbol_assignment` and `Script_assertion` are reusable units used both inside and outside `SECTIONS`.
  `Script_options` is the top-level script state owned by command-line/layout code: it collects non-`SECTIONS` symbol assignments/assertions, the `Version_script_info`, and the `Script_sections`.
  entry points `read_input_script`, `read_commandline_script`, `read_version_script`, and `read_dynamic_list` define the external ways script parsing enters gold.
- Dependencies/configuration: includes `elfcpp.h` and `script-sections.h`; forward-declares most linker-core types. `Script_options` exposes the main surface area consumed by `Command_line` and `Layout`.
- Integration role: this header ties together the two major halves shown in this work item: `script.cc` parses and populates `Script_options`, while `script-sections.cc` executes the `Script_sections` member during layout.
- Risks: many semantics depend on later phases rather than immediate parse-time validation, especially expression and symbol assignment evaluation. The API also exposes several mutable global-ish script states through one object, so ordering between parse, symbol finalization, and layout is critical.
- Study notes: for architecture, think of `Script_options` as the script session object, `Script_sections` as the section-layout executor, and `Expression` as the common currency passed through both parsing and layout phases.
