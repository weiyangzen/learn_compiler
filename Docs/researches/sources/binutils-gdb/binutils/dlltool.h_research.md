# Research: sources/binutils-gdb/binutils/dlltool.h

Source group: `group-000157-1b47788d32c4`
Grouped report: `Docs/researches/groups/group-000157-1b47788d32c4_research.md`

## `sources/binutils-gdb/binutils/dlltool.h`

Purpose: thin public interface for the `dlltool` parser/frontend around `.def` file handling. This header exposes the semantic callbacks that a lexer/parser invoke while reading module-definition directives for PE/COFF DLL generation.

Important symbols/configuration:
- `def_code`, `def_data`, `def_heapsize`, `def_stacksize`, `def_version`, `def_section`: setters for parsed DLL attributes.
- `def_description`, `def_library`, `def_name`: record descriptive/module-level metadata from the `.def`.
- `def_exports(...)`: central export-registration hook; wide parameter list suggests it captures export name/internal name/ordinal/flags/attributes.
- `def_import(...)`: import registration hook for imported symbols/modules.
- `yyparse`, `yylex`, `yyerror`, plus `yydebug`, `yyin`, `linenumber`: standard yacc/bison + lex/flex interface, confirming parser-driven design.

Dependencies:
- Assumes `FILE` is already declared before inclusion; this header itself does not include `<stdio.h>`.
- Tied to parser generator tooling through `yy*` symbols.

Integration role:
- Serves as the ABI boundary between generated parser code and the rest of `dlltool` implementation.
- The `def_*` routines are the semantic layer that converts parsed syntax into internal export/import/state updates.

Risks:
- Function signatures are old-style C and largely untyped semantically; the long positional parameter lists are error-prone.
- Header does not self-contain required type includes.
- Global parser state (`yyin`, `yydebug`, `linenumber`) makes reentrancy/thread-safety unlikely.

Study notes:
- To understand actual semantics, the next step is locating implementations of each `def_*` routine and the grammar that calls them.
- `def_exports` and `def_import` are the highest-value entry points for PE symbol modeling.
