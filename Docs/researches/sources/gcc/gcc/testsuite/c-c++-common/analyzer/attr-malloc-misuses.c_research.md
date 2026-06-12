# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/attr-malloc-misuses.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_void_return(void)`.
- Key calls/builtins: `__attribute__`, `malloc`, `void_return`, `free`, `void_args`, `has_malloc_with_void_args`, `no_args`, `has_malloc_with_no_args`.

## Control Flow
The executable surface is split across 1 function definition(s): `test_void_return`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `free`, `void_args`, `no_args`.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `'malloc' attribute ignored; valid only for functions` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.

## Test/Build Signals
- Line count: 18; function definitions: 1; includes: 0.
- Expected diagnostic directives: 2 warnings, 2 errors, 2 messages.
