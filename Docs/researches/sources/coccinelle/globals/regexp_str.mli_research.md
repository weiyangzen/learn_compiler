# Research: sources/coccinelle/globals/regexp_str.mli

## Purpose
This interface exposes the `Str`-only implementation of the abstract regexp API.

## Important APIs/Data Structures
- Abstract `regexp` type.
- `pcre_support`, `regexp`, `string_match`.

## Control Flow
The surface matches the generic regexp interface so callers can remain backend-agnostic.

## Dependencies
Concrete dependency details are hidden behind the abstract type.

## Integration Points
This module provides the fallback implementation for builds or runs that do not use PCRE syntax.

## Risks
The interface hides backend-specific regex syntax limitations, so callers must already understand the semantic consequences of switching implementations.

## Test/Build Signals
Compatibility with the shared regexp API is the main build signal; runtime tests should cover fallback matching semantics.
