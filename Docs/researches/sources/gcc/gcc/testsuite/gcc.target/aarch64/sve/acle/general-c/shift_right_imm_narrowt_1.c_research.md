# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_narrowt_1.c

## Purpose
Checks the top-half narrowing right-shift intrinsic `svshrnt`, including destination/source pairing rules and signedness matching.

## Important APIs/Data Structures
Intrinsics under test: `svshrnt`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Unlike the `...narrowb...` files, this test mutates both destination and source operands. It verifies that destination width must be half the source width, signedness must match, the shift must be an ICE in a legal range, and unsupported element classes are rejected.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.

## Integration Points
This file exercises the two-operand narrowing-overwrite API shape used by `svshrnt`.

## Risks
Because destination and source jointly determine the overload, the first diagnostic is highly sensitive to header overload ordering.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
