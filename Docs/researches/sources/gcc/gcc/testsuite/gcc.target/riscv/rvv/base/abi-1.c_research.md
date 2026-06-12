# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-1.c
## Purpose
This file is an RVV ABI smoke test that checks whether the builtin RVV typedef surface is available under the selected target profile. It does so by declaring one local variable of each expected type inside trivial functions, relying on successful compilation as the proof of availability.

## Important APIs/Data Structures
The file defines 60 trivial functions whose bodies each declare a single builtin RVV type such as the first visible example in the file. The active ISA contract comes from `-march=... `/* { dg-skip-if "test rvv intrinsic" { ! riscv_v } } */` adds an extra testsuite gate so the file runs only when RVV intrinsic support is available and the target does not match the excluded condition. There are no helper macros or includes; the builtin typedef names themselves are the API under test.

## Control Flow
There is no runtime path and almost no executable control flow: each function body consists of a single local-variable declaration. Compilation success or failure for each declaration is the entire test mechanism. Because there are no `dg-error` expectations, any unexpected unknown-type diagnostic fails the whole source.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile { target { ! riscv_xtheadvector } } } */`. Key test options or gating are carried by `/* { dg-skip-if "test rvv intrinsic" { ! riscv_v } } */`. These files are intentionally self-contained: they do not include headers because the builtin RVV typedef names are expected to be injected directly by the configured target support.

## Integration Points
These ABI files exercise GCC's exposed RVV builtin typedef namespace rather than autovectorized loop lowering. Across `abi-1.c` and `abi-10.c` through `abi-14.c`, the subset covers both baseline availability and profile-specific absence of tuple or wider grouped types under smaller `zve32x`/`zvl64b` style targets.

## Risks
The files are intentionally verbose and repetitive, which is useful for coverage but makes manual auditing for missing or duplicated type names difficult. Any change in builtin type naming policy or diagnostic text can trigger broad failures even if the underlying ABI intent is unchanged. Positive-only coverage cannot distinguish whether a missing type was intentionally omitted from the list or accidentally forgotten.

## Test/Build Signals
`/* { dg-do compile { target { ! riscv_xtheadvector } } } */` makes this compile-only. `/* { dg-skip-if "test rvv intrinsic" { ! riscv_v } } */` selects the exact RVV or Zve profile whose builtin type namespace is under test. The file passes if every builtin type name in the list is recognized and no unexpected diagnostic is emitted.
