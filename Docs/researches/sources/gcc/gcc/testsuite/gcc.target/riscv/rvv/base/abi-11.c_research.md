# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-11.c
## Purpose
This file is an RVV ABI surface-area test that intentionally mixes supported and unsupported tuple/vector types for the selected target profile. Its purpose is to confirm that GCC accepts the type names that should exist under the chosen `-march` and rejects the ones that exceed the available element or register-group capabilities.

## Important APIs/Data Structures
The file defines 226 trivial functions whose bodies each declare a single builtin RVV type such as the first visible example in the file. The active ISA contract comes from `-march=rv32gc_zve64f_zvfhmin` `dg-error` annotations appear 11 times and act as the negative oracle for type names that must be rejected in this ABI configuration.

## Control Flow
There is no runtime path and almost no executable control flow: each function body consists of a single local-variable declaration. Compilation success or failure for each declaration is the entire test mechanism. DejaGNU matches diagnostics inline via `dg-error`, so the file simultaneously checks positive acceptance for some type names and negative rejection for others.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile } */`. Key test options or gating are carried by `/* { dg-options "-O3 -march=rv32gc_zve64f_zvfhmin -mabi=ilp32d" } */`. These files are intentionally self-contained: they do not include headers because the builtin RVV typedef names are expected to be injected directly by the configured target support.

## Integration Points
These ABI files exercise GCC's exposed RVV builtin typedef namespace rather than autovectorized loop lowering. Across `abi-1.c` and `abi-10.c` through `abi-14.c`, the subset covers both baseline availability and profile-specific absence of tuple or wider grouped types under smaller `zve32x`/`zvl64b` style targets.

## Risks
The files are intentionally verbose and repetitive, which is useful for coverage but makes manual auditing for missing or duplicated type names difficult. Any change in builtin type naming policy or diagnostic text can trigger broad failures even if the underlying ABI intent is unchanged. Negative checks can become stale if the target profile gains additional legal types in newer toolchain revisions; then the inline `dg-error` annotations would start failing for the opposite reason.

## Test/Build Signals
`/* { dg-do compile } */` makes this compile-only. `/* { dg-options "-O3 -march=rv32gc_zve64f_zvfhmin -mabi=ilp32d" } */` selects the exact RVV or Zve profile whose builtin type namespace is under test. The file passes only if accepted declarations compile cleanly and all 11 annotated unknown-type errors appear where expected.
