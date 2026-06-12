# Research: sources/gcc/gcc/testsuite/gcc.target/cris/asmreg-1.c

## Purpose
This target-specific regression test exists to sanity check for asm register operands in syscall failed for cris-axis-linux-gnu due to a regmove bug. Hans-Peter Nilsson <hp@axis.com>. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_alloca, __builtin_memcpy`.
- Defined functions/entry points: `__syscall_getdents64, __getdents64`.
- Declared tagged types: `struct dirent64, struct kernel_dirent64`.
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=1).

## Control Flow
The compiler mainly needs to lower `__syscall_getdents64, __getdents64`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_alloca, __builtin_memcpy.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans.
