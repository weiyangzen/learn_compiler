# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/options_set_30.c

## Purpose
This file exercises AArch64 option canonicalization and emitted `.arch` feature strings. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 1 assembler expectation(s) rather than reusable program output. The source defines `main`. The leading non-directive comment highlights: Make sure we prefer the sve2-X aliases over sve-X..

## Important APIs/data structures
Primary code-visible elements are defined functions `main`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The testcase executes through `main` with a direct compute-and-check path. Runtime-oriented cases in this directory usually validate results in `main` and then rely on the process exit status, with any `dg-final` scans acting as secondary build-time confirmation.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -march=armv8-a+sve2+sve-aes+sve-bitperm+sve-sm4+sve-sha3. The test also relies on AArch64-specific frontend, ABI, or driver behavior rather than target-independent C semantics alone.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission, driver/option canonicalization. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Driver-option normalization tests can fail when feature defaults are updated, even if generated code remains correct. Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -march=armv8-a+sve2+sve-aes+sve-bitperm+sve-sm4+sve-sha3. Post-build verification uses 1 assembler scan(s).
