# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/analyzer-decls.h

## Purpose
- This header provides declaration-only hooks that GCC analyzer tests include to interrogate analyzer state without linking real implementations.
- Its role is infrastructural rather than diagnostic-by-itself: it defines `NULL` when needed and exposes special `__analyzer_*` entry points consumed by neighboring analyzer tests.

## Important APIs/Data Structures
- Functions under test: `__analyzer_break`, `__analyzer_describe`, `__analyzer_dump`, `__analyzer_dump_capacity`, `__analyzer_dump_dot`, `__analyzer_dump_escaped`, `__analyzer_dump_exploded_nodes`, `__analyzer_dump_named_constant`, `__analyzer_dump_path`, `__analyzer_dump_region_model`.
- Declared types/macros/attributes: `#define ANALYZER_DECLS_H`; `#define NULL nullptr`; `#define NULL 0`; `#define NULL ((void *)0)`; `__attribute__ ((nothrow));`.
- Analyzer-specific pseudo-APIs referenced: `__analyzer_break`, `__analyzer_describe`, `__analyzer_dump`, `__analyzer_dump_capacity`, `__analyzer_dump_dot`, `__analyzer_dump_escaped`, `__analyzer_dump_exploded_nodes`, `__analyzer_dump_named_constant`, `__analyzer_dump_path`, `__analyzer_dump_region_model`, `__analyzer_dump_state`, `__analyzer_dump_xml`, `__analyzer_eval`, `__analyzer_get_unknown_ptr`, `__analyzer_get_strlen`.

## Control Flow
- There is no runtime control flow in this header. It is a pure declaration surface that other analyzer tests compile against.

## Dependencies
- No local includes are required; most semantics come from builtins, forward declarations, attributes, or implicit libc/GCC knowledge modeled by the compiler.
- Neighboring analyzer tests depend on these declarations but no implementation object is expected during compile-only runs.

## Integration Points
- This file integrates with GCC static analyzer test infrastructure, where `dg-*` expectations validate path-sensitive diagnostics rather than normal code generation behavior.
- It also touches compiler-special interfaces that bypass ordinary libraries: `__analyzer_break`, `__analyzer_describe`, `__analyzer_dump`, `__analyzer_dump_capacity`, `__analyzer_dump_dot`, `__analyzer_dump_escaped`, `__analyzer_dump_exploded_nodes`, `__analyzer_dump_named_constant`.

## Risks
- The test is brittle in the usual GCC-testsuite way: small wording shifts, note placement changes, or altered range formatting can fail the case even when the underlying warning is still conceptually correct.
- Because these are declaration-only stubs, signature drift between this header and analyzer internals would silently invalidate many analyzer tests at once.

## Test/Build Signals
- No explicit `dg-do` action is present here; this file is likely consumed by other tests or uses the testsuite default behavior.
- Source size signal: 110 lines, 15 detected function-like definitions, 0 explicitly annotated diagnostic sites.
