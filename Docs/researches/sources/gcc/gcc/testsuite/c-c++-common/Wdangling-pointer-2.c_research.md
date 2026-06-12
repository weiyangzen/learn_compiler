# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-pointer-2.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/63272 - GCC should warn when using pointer to dead scoped. Its main purpose is to exercise dangling pointer diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: nowarn_addr, nowarn_ptr, nowarn_cond_ptr, nowarn_loop_ptr, nowarn_intptr_t, nowarn_string_literal, nowarn_extern_array, nowarn_static_array, nowarn_alloca, nowarn_return_local_addr, warn_return_local_addr, nowarn_return_alloca.... Referenced declarations/hooks: alloca, malloc, memchr, strchr, sink. Important data structures and compile-time helpers: typedefs: intptr_t, size_t; macros: EXTERN_C, EXTERN_C, NOIPA, sink; attributes under test: noipa.

## Control Flow
Compilation enters the test through 26 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=11, else=6, for=2, do=1, return=13, case=1. The expected outcome is annotation-driven: 13 expected warning annotation(s), 11 contextual message/note annotation(s).

## Dependencies
Pragmas used: GCC diagnostic push; GCC diagnostic ignored "-Wdangling-pointer"; GCC diagnostic pop. Harness options: -O2 -Wall -Wno-uninitialized -Wno-return-local-addr -ftrack-macro-expansion=0. External symbols/types assumed by the test: int eia[].

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Whitespace, Unicode controls, and source-location bookkeeping are brittle here; even innocuous formatting changes can invalidate the intended line binding. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O2 -Wall -Wno-uninitialized -Wno-return-local-addr -ftrack-macro-expansion=0. 13 expected warning annotation(s), 11 contextual message/note annotation(s) Leading file comment signal: PR middle-end/63272 - GCC should warn when using pointer to dead scoped.
