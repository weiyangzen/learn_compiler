# Research: sources/autoconf/lib/autoconf/lang.m4

## Purpose
This file is the core language abstraction layer for Autoconf. It defines how languages are registered, selected, and stacked; how generic test sources are emitted; how compilers and preprocessors are discovered; and how executable and object suffixes are inferred for the active language.

## Important APIs/data structures
- `AC_LANG_CASE`, `_AC_LANG_DISPATCH`, `_AC_LANG_SET`, `AC_LANG`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_SAVE`, and `AC_LANG_RESTORE` manage the current language and the language stack.
- `AC_LANG_DEFINE` is the central registration primitive. It binds a language name to its abbreviation, environment prefix, compiler variable, inherited implementations, and shell command templates.
- `AC_LANG_CONFTEST`, `AC_LANG_SOURCE`, `AC_LANG_PROGRAM`, `_AC_LANG_NULL_PROGRAM`, `_AC_LANG_IO_PROGRAM`, `AC_LANG_CALL`, `AC_LANG_FUNC_LINK_TRY`, `AC_LANG_BOOL_COMPILE_TRY`, and `AC_LANG_INT_SAVE` define the generic source-generation contract that individual languages may override.
- `AC_LANG_COMPILER`, `AC_LANG_PREPROC`, and their `*_REQUIRE` wrappers mediate compiler and preprocessor discovery.
- `_AC_COMPILER_EXEEXT`, `_AC_COMPILER_OBJEXT`, `_AC_COMPILER_EXEEXT_DEFAULT`, `_AC_COMPILER_EXEEXT_CROSS`, and related reject-pattern macros determine output suffixes and cross-compiling state.
- `AC_NO_EXECUTABLES` rewrites `AC_LINK_IFELSE` to forbid link tests after a configure script has declared that executables should not be used.

## Control flow
Most Autoconf feature tests begin by assuming a current language, usually C. `AC_LANG` switches the active language by dispatching to the language-specific `AC_LANG(NAME)` specialization registered through `AC_LANG_DEFINE`, while `AC_LANG_PUSH` and `AC_LANG_POP` bracket temporary switches used inside probe macros.

When a test needs source text, the generic macros call language-specialized emitters through dispatch. If a language did not override a behavior, the default implementations from this file produce a `conftest` source file, a null program, a file-writing program, or function-call/link snippets as appropriate.

Compiler setup is staged. `AC_LANG_COMPILER_REQUIRE` ensures the current language’s compiler has been discovered, and `AC_LANG_PREPROC_REQUIRE` layers the preprocessor on top. Suffix detection then compiles and links trial programs, searches the filesystem while filtering known junk outputs, records `EXEEXT` and `OBJEXT`, and infers `cross_compiling` by running a file-producing executable when possible.

## Dependencies
- Relies on the rest of Autoconf core for shell messaging, cache helpers, compile/link/run drivers, and temporary-file cleanup.
- Language-specific modules such as `c.m4`, `fortran.m4`, or `go.m4` plug into the registration and dispatch hooks defined here.
- External dependence on the active compiler, linker, shell, and filesystem semantics when inferring suffixes and executable behavior.

## Integration points
- Foundational dependency for nearly every compile-, preprocess-, link-, and run-based macro in Autoconf.
- Exposes `EXEEXT`, `OBJEXT`, language-specific compiler variables, and `cross_compiling` state to downstream configure logic.
- `AC_NO_EXECUTABLES` is an integration hook for toolchains, such as GCC support libraries, that need configure-time probing without reliable final linking.

## Risks
- This file is highly central. Small changes to dispatch, source generation, or suffix detection can destabilize wide areas of the macro library.
- The executable/object suffix heuristics are shaped by many historic platform edge cases; removing a workaround can reintroduce failures on non-mainstream toolchains.
- `AC_NO_EXECUTABLES` works by redefining a core macro at configure-generation time, which is effective but fragile if other macros assume normal link-test semantics.

## Test/build signals
- Healthy behavior yields valid `conftest` source files, successful compiler/preprocessor discovery, populated `EXEEXT` and `OBJEXT`, and a sensible `cross_compiling` decision.
- Failure modes include inability to create executables, inability to infer object suffixes, or link-test hard errors after `AC_NO_EXECUTABLES`.
- The presence of language-specific overrides such as `AC_LANG_PROGRAM(Go)` is a signal that the generic dispatch mechanism is working.
