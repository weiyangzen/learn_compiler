# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/call-summaries-pr107158-2.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `failed(const char *message)`, `string_dup(const char *string)`, `store_data(const char *name, const char *type)`, `parse_tbl(char *buffer)`, `makecfg(FILE *ifp, FILE *ofp, FILE *ofp2)`.
- Key calls/builtins: `__attribute__`, `__ctype_b_loc`, `malloc`, `strlen`, `fgets`, `perror`, `exit`, `strcpy`.
- Important data structures/types: structs `_IO_FILE`, `mydata`; typedefs `size_t`, `FILE`.
- Macros: `_Noreturn`.

## Control Flow
The executable surface is split across 5 function definition(s): `failed`, `string_dup`, `store_data`, `parse_tbl`, `makecfg`. Control flow is intentionally compact and diagnostic-driven, with 6 branches, 6 loops, 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `fgets`, `perror`, `__ctype_b_loc`, `malloc`, `exit`, `strcpy`, `strlen`.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fanalyzer-call-summaries -Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex -fno-exceptions`.
- Conditional integration: `"c++98 has no noreturn attribute" { c++98_only`.

## Risks
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 113; function definitions: 5; includes: 0.
- `dg-additional-options`: `-fanalyzer-call-summaries -Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex -fno-exceptions`.
- `dg-skip-if`: `"c++98 has no noreturn attribute" { c++98_only`.
- Expected diagnostic directives: 2 bogus.
- Negative expectations: 2 `dg-bogus` guard(s), including `leak`, `leak`.
