# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsizeof-pointer-memaccess5.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wsizeof-pointer-memaccess. It uses the Wsizeof-pointer-memaccess5 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/117230.

## Important APIs/data structures
- Function definitions under test: foo, bar, baz, qux.
- Declared helper/prototype surface: __attribute__, __builtin_memcpy, __builtin_memcmp.
- Attribute spellings exercised: vector_size (sizeof (int.

## Control flow
Top-level executable coverage comes from foo, bar, baz, qux. Control constructs exercised include 2 return.

## Dependencies
Declared external or forward APIs: __attribute__, __builtin_memcpy, __builtin_memcmp. Compiler builtins referenced: __builtin_memcpy, __builtin_memcmp.

## Integration points
DejaGnu action: compile. Primary harness options: -Wsizeof-pointer-memaccess. The integration contract is the inline `dg-*` expectations in Wsizeof-pointer-memaccess5.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 29 source lines, 1 dg-do markers, 1 dg-options markers, 4 dg-warning markers.
