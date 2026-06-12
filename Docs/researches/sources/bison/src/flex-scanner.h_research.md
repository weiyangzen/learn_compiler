# Research: sources/bison/src/flex-scanner.h

- Purpose: Centralizes compatibility glue shared by multiple Flex-generated scanners in Bison.
- Important APIs/data structures: `FLEX_VERSION` macro; version-gated diagnostic pragmas; legacy Flex accessor declarations; prefixed aliases for `last_string`, `yyleng`, and `yytext`; fallback `yylex_destroy`; obstack-based string-building macros `STRING_GROW`, `STRING_SGROW`, `STRING_FINISH`, `STRING_1GROW`, and `STRING_FREE`.
- Control flow: The header is included into generated scanners after `FLEX_PREFIX` is defined, then its macros adapt generated names, suppress compiler warnings for known Flex output issues, and provide a shared string-accumulation workflow for scanner actions.
- Dependencies: Generated Flex macros like `YY_FLEX_MAJOR_VERSION`, `FLEX_PREFIX`, and scanner internals such as `yytext`, `yyleng`, and `YY_CURRENT_BUFFER`; optionally `struct obstack`.
- Integration points: Shared by `scan-code.l`, `scan-gram.l`, and `scan-skel.l`, ensuring consistent behavior across scanners despite Flex version differences.
- Risks: It relies on generated Flex internals that vary by version; macro-heavy behavior can be fragile when scanner generation changes; `STRING_FREE` semantics differ slightly between debug and release builds.
- Test/build signals: The version-gated warning suppressions and legacy declarations are primarily build-compatibility signals, while the obstack macros are exercised indirectly by scanner tests.
