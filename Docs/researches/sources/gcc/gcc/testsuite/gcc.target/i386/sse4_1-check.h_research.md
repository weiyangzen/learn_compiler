# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse4_1-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/sse4_1-check.h` is a reusable SSE4.1 test helper header. It supplies the harness entry point and gates execution on host feature support before dispatching to a feature-specific test hook.

## Important APIs/Data Structures
- Functions present: do_test, main.
- Important macros/constants: MASK.
- Notable attributes: noinline.

## Control Flow
`main` probes CPUID or target availability, then dispatches through `do_test` into the feature-specific test hook. That keeps hardware gating and the actual semantic checks separated so included test sources only need to define the hook.

## Dependencies
- Headers included directly: <stdlib.h>, "cpuid.h", "m128-check.h".
- `dg-options`: none.
- `dg-require-effective-target`: none.
- External integration is through the GCC testsuite/DejaGnu driver rather than project-local runtime libraries.

## Integration Points
The main integration target is GCC's i386/x86 backend, especially how it lowers `SSE4.1` source patterns under the file's fixed options. The file also plugs into nearby testsuite helpers via local includes such as "cpuid.h", "m128-check.h". As a header, its stable contract is the macros/functions it exports to sibling test translation units, plus any CPUID/OS gating logic embedded in the harness.

## Risks
- The file is small, but it still encodes backend expectations that can shift under optimizer, ABI, or intrinsic-expansion refactors.

## Test/Build Signals
- `dg-do`: none.
- `dg-options`: none.
- `dg-require-effective-target`: none.
- Scan directives: assembler=0, assembler-times=0, assembler-not=0, tree=0, tree-times=0, tree-not=0, rtl=0, rtl-times=0, rtl-not=0, function-bodies=0.
- Diagnostic expectations: warnings=0, errors=0.
