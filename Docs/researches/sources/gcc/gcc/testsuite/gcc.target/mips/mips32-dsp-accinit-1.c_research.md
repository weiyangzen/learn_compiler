# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips32-dsp-accinit-1.c

## Purpose
Check how the backend initializes DSP accumulators before a `madd` chain, with the expected sequence depending on tuning.

## Important APIs/Data Structures
Target builtins: `__builtin_mips_madd`.
Defined entry points/helpers: `f`.

## Control Flow
Control flow is intentionally simple so code generation is dominated by the target pattern under test rather than surrounding logic.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mdspr2 -mgp32 -mtune=74kc`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mdspr2 -mgp32 -mtune=74kc`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-options "-mdspr2 -mgp32 -mtune=74kc" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\tmult\t\\\$ac.,\\\$0,\\\$0`, `mthi\t`, `mtlo\t`.
