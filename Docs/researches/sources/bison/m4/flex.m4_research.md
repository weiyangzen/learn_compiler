# Research: sources/bison/m4/flex.m4

- Purpose: Reimplements `AC_PROG_LEX` behavior around Flex/Lex detection and then probes Flex-specific capabilities that Bison needs from generated scanners.
- Important APIs/data structures: `AC_PROG_LEX`, internal `_AC_PROG_LEX_YYTEXT_DECL`; cache variables `ac_cv_prog_lex_is_flex`, `ac_cv_prog_lex_supports_header_opt`, `ac_cv_prog_lex_root`, `ac_cv_lib_lex`, `ac_cv_prog_lex_yytext_pointer`; substitutions `LEX_IS_FLEX`, `LEX_OUTPUT_ROOT`, `LEXLIB`, `FLEX_SUPPORTS_HEADER_OPT`; optional `YYTEXT_POINTER` define.
- Control flow: The macro locates `flex` or `lex`, runs generated `.l` probes to detect Flex, tests `--header=FILE`, infers the generated output root from created files, links candidate scanner libraries, and finally checks whether `yytext` defaults to `char *`.
- Dependencies: Autoconf, the lexer generator itself, the C toolchain for link checks, temporary `conftest.l`/generated scanner files, and standard scanner libraries `-lfl` or `-ll`.
- Integration points: Feeds downstream scanner builds, especially code that needs generated headers, correct `LEXLIB`, and compatibility with pointer-style `yytext`.
- Risks: The output-root detection assumes only `lex.yy.c` or `lexyy.c`; scanner-library probing links generated code directly and can vary by platform; the cleanup only removes the generated C file, not any optional header file.
- Test/build signals: `AC_MSG_ERROR` aborts if no lexer output file is found; successful results are cached and substituted into make/configure output for later compile rules.
