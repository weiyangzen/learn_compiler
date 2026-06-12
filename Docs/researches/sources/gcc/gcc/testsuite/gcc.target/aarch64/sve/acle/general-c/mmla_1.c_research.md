# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_1.c

## Purpose
Provides broad negative and positive coverage for matrix multiply-accumulate intrinsics `svmmla` and `svmmla_s32` when all required MMLA-related ISA extensions are present. It verifies signedness rules, lane shapes, return-type expectations, and float versus integer overload dispatch.

## Important APIs/Data Structures
Intrinsics under test: `svmmla`, `svmmla_s32`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint32_t`, `svint8_t`, `svuint32_t`, `svuint8_t`.
Local entry points: `f1`, `f2`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` concentrates on the explicitly typed integer form and its return type. Function `f2` then drives the overloaded `svmmla` name through invalid predicate/scalar uses, signedness mismatches, unsupported element widths, and extension-specific float forms before ending with representative valid calls.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve+i8mm+f32mm+f64mm`.

## Integration Points
This test binds together ACLE overload selection, feature gating from `-march=armv8.2-a+sve+i8mm+f32mm+f64mm`, and GCC diagnostics for mixed signed/unsigned matrix operands.

## Risks
Any change to how generic `svmmla` spells feature errors or signedness mismatches will affect this file. It also implicitly depends on the extension split between integer MMLA, `f32mm`, and `f64mm` remaining stable.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve+i8mm+f32mm+f64mm.
