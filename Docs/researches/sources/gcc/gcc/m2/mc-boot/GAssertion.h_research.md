# Research: sources/gcc/gcc/m2/mc-boot/GAssertion.h
## Purpose
This header publishes the single assertion API used by generated Modula-2 code.

## Important APIs/Data Structures
It declares `Assertion_Assert(bool Condition)`. No public data structures are defined.

## Control Flow
There is no executable flow in the header; it only wraps the declaration with standard generated guards and `extern "C"`.

## Dependencies
It includes `config.h`, `system.h`, and `stdbool.h`.

## Integration Points
`GAssertion.cc` provides the implementation, and `GDynamicStrings.cc` is one visible consumer in this subset.

## Risks
The declaration exposes only a boolean condition, so callers cannot pass richer failure context through this API.

## Test/Build Signals
The header follows the generated `EXTERN` pattern and has no inline checks or test helpers.
