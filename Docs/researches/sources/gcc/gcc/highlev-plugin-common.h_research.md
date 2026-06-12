# Research: sources/gcc/gcc/highlev-plugin-common.h

## Purpose
Provides the small shared return-code contract for high-level plugin callback invocation across GCC, ICI, and high-level plugin consumers.

## Important APIs/data structures
- Return-code macros:
  - `PLUGEVT_SUCCESS`
  - `PLUGEVT_NO_EVENTS`
  - `PLUGEVT_NO_SUCH_EVENT`
  - `PLUGEVT_NO_CALLBACK`

## Control flow
There is no executable logic here. The file standardizes integer result codes that higher-level plugin dispatch code can return to indicate success, missing event registrations, unknown events, or absent callbacks.

## Dependencies
- No nontrivial includes or type dependencies beyond standard preprocessing.

## Integration points
- Intended to be included by plugin event dispatch code on both GCC and plugin sides.
- Acts as a tiny ABI/shared-header contract between multiple components.

## Risks
- Because the API is just raw integer macros, accidental collisions or inconsistent interpretation in callers are possible if downstream code hardcodes values or extends the set informally.
- Lacks enum typing, so misuse is not type-checked.

## Test/build signals
- No tests in this file.
- Build signal is simply successful inclusion by plugin-related translation units.
