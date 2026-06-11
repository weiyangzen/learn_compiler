# Research: sources/binutils-gdb/gold/script.cc

Source group: `group-000443-74e6d3bdea1b`
Grouped report: `Docs/researches/groups/group-000443-74e6d3bdea1b_research.md`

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
