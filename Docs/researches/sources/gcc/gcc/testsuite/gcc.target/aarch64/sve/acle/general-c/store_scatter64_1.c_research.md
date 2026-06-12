# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter64_1.c

## Purpose
Checks `svst1q_scatter`, the SVE2.1 64-bit-base quadword scatter store form.

## Important APIs/Data Structures
Intrinsics under test: `svst1q_scatter`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` verifies feature gating to `+sve2p1`, then checks that the base is exactly an `svuint64_t` vector and that the stored operand is an accepted vector rather than a scalar, predicate, or struct.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("+sve2p1")`.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This test targets the new `q` scatter built-ins introduced with SVE2.1 and their stricter 64-bit base requirement.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
As an early-extension API, both supported data shapes and diagnostic wording may still change.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
