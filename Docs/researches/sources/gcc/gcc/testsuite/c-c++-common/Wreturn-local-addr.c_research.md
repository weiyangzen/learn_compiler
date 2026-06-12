# Research: sources/gcc/gcc/testsuite/c-c++-common/Wreturn-local-addr.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wreturn-local-addr. It uses the Wreturn-local-addr scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/90737 - inconsistent address of a local converted to intptr_t.

## Important APIs/data structures
- Function definitions under test: return_addr_local_as_int, get_addr_local_as_int, return_addr_label_as_int, get_addr_label_as_int.

## Control flow
Top-level executable coverage comes from return_addr_local_as_int, get_addr_local_as_int, return_addr_label_as_int, get_addr_label_as_int. Control constructs exercised include 4 if, 3 return.

## Dependencies
Compiler builtins referenced: __builtin_abort.

## Integration points
DejaGnu action: compile. Primary harness options: -O1 -Wall -Wreturn-local-addr -fdump-tree-optimized. The integration contract is the inline `dg-*` expectations in Wreturn-local-addr.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 47 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-final markers.
