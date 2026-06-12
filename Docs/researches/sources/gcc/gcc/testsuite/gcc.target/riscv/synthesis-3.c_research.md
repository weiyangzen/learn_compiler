# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-3.c

## Purpose
This file probes a smaller family of RV64 constants that contain repeated high-order chunks and long runs of zeros. It uses 65 leaf functions to ensure GCC synthesizes these structured literals efficiently under `rv64gcb`, without pinning every individual function to a hand-written sequence.

## Important APIs/Data Structures
The test corpus is the list of `foo_<hex>()` functions, where the encoded constants often repeat a nibble or subword pattern such as `0x12...12...`, `0x24...24...`, or `0x30...`. The important harness elements are the same DejaGnu compile directives plus one aggregate `scan-assembler-times` regex over `add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli`, with expected total `248`.

## Control Flow
Control flow is trivial at C level: every function returns immediately. At code-generation level, the backend must choose between building the value through incremental shifts/adds, using `bseti` for sparse bits, or falling back to a more generic `li` path. The test accepts any mix inside the approved instruction family as long as the total count remains stable.

## Dependencies
The test depends on RV64 support, the `rv64gcb` ISA configuration, the RISC-V constant expander, and DejaGnu's assembler scanning. It also relies on the optimization-mode filter to keep code size and dead-code artifacts predictable.

## Integration Points
This case integrates with the backend's heuristics for multi-stage immediate formation, especially when constants have repeated structure but are not simple mirrored halves. Any change in how GCC values `sh1add`/`sh2add`/`sh3add` versus plain shifts and adds will surface here.

## Risks
The broad regex keeps the test resilient to small sequence changes, but it also loses per-constant precision. A backend regression affecting a few constants can be obscured if other constants get shorter. The constants are also hand-enumerated, so coverage depends on how representative this chosen subset remains over time.

## Test/Build Signals
Compile-only test. Guarded by `!riscv_abi_e` and `rv64`, built with `-march=rv64gcb`, and restricted away from non-target optimization modes. Success requires exactly `248` matches from the approved instruction set in the generated assembler.
