# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/sdata-section.h

## Purpose
Centralizes the `.sdata` section attribute used by the relocation-compatibility test and hides it on non-MIPS targets.

## Important APIs/Data Structures
Key macros include `SDATA_SECTION`. The file mainly works through extern entry points such as `abort`.

## Control Flow
The header uses a target conditional to either define `SDATA_SECTION` as a `.sdata` attribute or leave it empty. Downstream TUs rely on that single macro to stay in sync.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `sdata` test family, not a standalone executable test.

## Risks
Attribute-driven layout changes make the file sensitive to target ABI rules, warning defaults, and backend alignment decisions. Section attributes can fail in ways that only appear on specific assemblers or relocation models, so this test may only catch problems on the affected target family.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
