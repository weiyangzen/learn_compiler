# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-10.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_malloc, __builtin___snprintf_chk, __builtin_object_size The test exercises object-size modes 1. Defined functions: foo. Harness directives present: dg-do, dg-options, dg-skip-if, dg-final.

## Control Flow
Defined functions: foo. Control-flow keywords seen: if=1, for=1, return=1.

## Dependencies
Harness dependencies: dg-options=-O2 -fdump-tree-early_objsz-details; dg-skip-if=packed attribute missing for drone_source_packet" { "epiphany-*-*.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes. Target gating means failures may be configuration-specific rather than universally reproducible.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -fdump-tree-early_objsz-details. Final checks: scan-tree-dump "maximum object size 21" "early_objsz", scan-tree-dump "maximum subobject size 16" "early_objsz".
