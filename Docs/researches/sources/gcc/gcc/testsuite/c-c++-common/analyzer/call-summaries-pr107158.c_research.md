# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/call-summaries-pr107158.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `string_dup(const char *string)`, `store_data(const char *name, const char *type)`, `parse_tbl(char *buffer)`.
- Key calls/builtins: `__ctype_b_loc`, `__attribute__`, `malloc`, `strlen`, `failed`, `strcpy`, `__nonnull__`, `__alloc_size__`.
- Important data structures/types: structs `mydata`; typedefs `size_t`.

## Control Flow
The executable surface is split across 3 function definition(s): `string_dup`, `store_data`, `parse_tbl`. Control flow is intentionally compact and diagnostic-driven, with 6 branches, 5 loops, 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `__ctype_b_loc`, `malloc`, `strcpy`, `strlen`.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fanalyzer-call-summaries -Wno-analyzer-symbol-too-complex -fno-exceptions`.

## Risks
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.

## Test/Build Signals
- Line count: 83; function definitions: 3; includes: 0.
- `dg-additional-options`: `-fanalyzer-call-summaries -Wno-analyzer-symbol-too-complex -fno-exceptions`.
- Expected diagnostic directives: 2 bogus.
- Negative expectations: 2 `dg-bogus` guard(s), including `leak`, `leak`.
