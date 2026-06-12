# Research: sources/gcc/gcc/d/dmd/id.h

## Purpose
Provides the bootstrap entry point for the compiler's interned identifier table initialization.

## Important APIs/data structures
The only declared API is `Id::initialize()`. The struct exists as a namespace-like holder rather than a data container.

## Control flow
This header implies a one-time startup flow: compiler initialization calls `Id::initialize()`, which is expected to pre-populate well-known identifiers so later semantic and codegen passes can compare canonical pointer identities instead of raw strings.

## Dependencies
No direct includes beyond the pragma guard, which keeps this header lightweight and usable early in initialization.

## Integration points
Pairs naturally with `identifier.h`, where identifiers are pooled and compared by address. Code such as `expr.cc` already relies on pooled identifiers for special cases like `__ctfe`.

## Risks
The contract is tiny but foundational. If initialization ordering is wrong, subsystems may create duplicate pooled identifiers or miss special builtins, leading to subtle semantic mismatches instead of obvious type errors.

## Test/build signals
Build signal is minimal because only the declaration must exist. Runtime signal is that well-known identifiers behave as interned singletons across parsing, semantic analysis, and lowering.
