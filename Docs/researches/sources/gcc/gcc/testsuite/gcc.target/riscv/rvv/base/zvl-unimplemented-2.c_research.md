# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvl-unimplemented-2.c

## Purpose
Negative compile test that verifies GCC rejects oversized RVV VLEN requests with the expected `sorry, unimplemented` diagnostic.

## Important APIs/Data Structures
There is no intrinsic API surface here. The important inputs are the compile options themselves, especially the oversized `-march=...zvl8192b` request and the `-mrvv-vector-bits` mode, because the test exists solely to drive GCC into its VLEN-limit diagnostic path.

## Control Flow
There is no executable body beyond `foo()`. Control flow stays entirely in the testsuite harness: DejaGNU invokes compilation with an oversized `-march`/`-mrvv-vector-bits` configuration and then matches the emitted diagnostic text.

## Dependencies
Compiler options: `"-O3 -march=rv64gcv_zvl8192b -mabi=lp64d -mrvv-vector-bits=scalable"`. No explicit local include beyond built-in language facilities. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the GCC RISC-V testsuite as a negative compile case. DejaGNU compiles it under an intentionally unsupported RVV configuration and treats the exact backend rejection as the success criterion.

## Risks
The main risk is diagnostic drift: if GCC changes the wording, location, or staging of the unimplemented-VLEN message, the test may fail even if the rejection behavior is still correct.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-O3 -march=rv64gcv_zvl8192b -mabi=lp64d -mrvv-vector-bits=scalable"`. Validation signal count: 1 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
