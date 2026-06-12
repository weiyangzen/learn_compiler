# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/attr-const-2.c

## Purpose
This file is an analyzer testcase for how function attributes change taint, lifetime, or string reasoning. It models storage lifetime through `malloc`, `free`, `__builtin_malloc`, `__builtin_free`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test(int a)`.
- Key calls/builtins: `const_p`, `__attribute__`, `do_stuff`, `__builtin_malloc`, `__builtin_free`.

## Control Flow
The executable surface is split across 1 function definition(s): `test`. Control flow is intentionally compact and diagnostic-driven, with 3 branches, 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `const_p`, `do_stuff`; compiler builtins such as `__builtin_*` intrinsics.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.

## Test/Build Signals
- Line count: 16; function definitions: 1; includes: 0.
- Expected diagnostic directives: 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `uninit`.
