# Research: sources/gcc/gcc/testsuite/c-c++-common/spellcheck-reserved.c

## Purpose
- Provides a testsuite support fragment or compile unit consumed by other listed tests.
- The file targets option or identifier spellchecking diagnostics.

## Important APIs/Data Structures
- Locally defined functions: `implementation`, `test`, `test_2`, `test_3`, `test_4`, `test_5`.
- Preprocessor macros: `__SOME_MACRO`.
- Named data structures in local text: typedefs `__ino_t`, `__u_char`.
- Compiler builtins exercised directly: `__builtin_strtchr`, `__builtin_strchr`, `__builtin_strrchr`.

## Control Flow
- Local function flow summary: `implementation`: mostly straight-line expressions/returns. `test`: calls `__builtin_strtchr`. `test_2`: calls `_builtin_strchr`. `test_3`: mostly straight-line expressions/returns. `test_4`: mostly straight-line expressions/returns. `test_5`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-options "-nostdinc"`; `dg-error "did you mean 'int'"`; `dg-error "did you mean 'char'"`; `dg-bogus "__SOME_MACRO"`; `dg-error "'SOME_MACRO'" "" { target *-*-*`; `dg-line misspelled_reserved`; `dg-error "did you mean '__builtin_strchr'" "" { target c`; `dg-error "'__builtin_strtchr' was not declared in this scope; did you mean '__builtin_strrchr'\\?" "" { target c++`; ....
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "did you mean 'int'"`; `dg-error "did you mean 'char'"`; `dg-error "'SOME_MACRO'" "" { target *-*-*`; `dg-error "did you mean '__builtin_strchr'" "" { target c`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Option signals: `dg-options "-nostdinc"`.
