# Research: sources/binutils-gdb/gdb/yy-remap.h

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/yy-remap.h`
- Purpose: preprocessor-based renaming of yacc global symbols so multiple generated parsers can coexist in one GDB binary.
- Important symbols: `GDB_YY_REMAP_PREFIX`, token-pasting macros `GDB_YY_REMAP_{1,2}`, and remaps for `yyparse`, `yylex`, `yyerror`, tables, stacks, and debug arrays.
- Dependencies: callers must define `GDB_YY_REMAP_PREFIX` before inclusion; assumes traditional yacc/Bison global symbol set.
- Integration role: link-time namespace isolation for parser objects.
- Risks: only remaps the known yacc-era globals; newer parser generators adding different exported names can still collide.
