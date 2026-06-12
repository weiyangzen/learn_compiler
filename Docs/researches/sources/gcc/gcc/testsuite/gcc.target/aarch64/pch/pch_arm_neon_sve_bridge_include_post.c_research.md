# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/pch/pch_arm_neon_sve_bridge_include_post.c

## Purpose
This file exercises AArch64 precompiled-header coverage for the NEON/SVE bridge headers. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through the compile/run result itself rather than reusable program output. The source defines `set`.

## Important APIs/data structures
Primary code-visible elements are defined functions `set`. Included headers: "pch_arm_neon_sve_bridge_include_post.h", <arm_neon_sve_bridge.h>. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The source first includes the generated PCH-facing header, then immediately uses the post-include intrinsic surface in one or a few thin wrappers. That keeps runtime logic trivial while stress-testing PCH state reuse and header visibility after deserialization.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Header dependencies visible in the file are "pch_arm_neon_sve_bridge_include_post.h", <arm_neon_sve_bridge.h>. The test also relies on AArch64-specific frontend, ABI, or driver behavior rather than target-independent C semantics alone.

## Integration points
The testcase integrates with the AArch64 backend, the PCH reader/writer plus Arm intrinsic headers. For PCH cases, the critical integration is between serialized header state and later intrinsic use in normal compilation.

## Risks
PCH tests are sensitive to header-ordering changes and to differences between serialized and non-serialized intrinsic state.

## Test/build signals
DejaGnu mode: `compile`. There are no `dg-final` scan directives; success is determined by compilation or execution outcome.
