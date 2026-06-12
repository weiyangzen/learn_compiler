# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/struct_vect_1.c

## Purpose
- This testcase checks recognition of structured/interleaved loads and stores, expecting the vectorizer and AArch64 SVE backend to form `ld2`/`ld3`/`ld4` and matching `st*` operations instead of scalarized memory traffic.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `NAME`, `__attribute__`.
- Macro-generated coverage is driven by `TYPE`, `NAME`, `N`, which expands the same source idea across multiple data widths, types, or operand variants.

## Control Flow
- The core control flow is loop-centric: the file presents one or more small kernels whose body shape is chosen to trigger a specific vectorizer or instruction-selection path.
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.
- Each helper loop walks interleaved arrays with factors 2, 3, or 4, making the memory pattern simple enough for structured load/store recognition but broad enough to test multiple element widths.

## Dependencies
- Compilation options encoded in the testcase: `-O2 -ftree-vectorize --save-temps`.
- Header/source dependencies visible in the file: `stdint.h`.
- DejaGNU mode selection comes from `{ dg-do assemble { target aarch64_asm_sve_ok } }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The test integrates with interleaved-access recognition in the vectorizer and with the backend emitters for structured `ldN`/`stN` SVE memory operations.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.
- Assemble-only coverage proves instruction selection but does not directly check runtime correctness, so semantic regressions could pass if they still produce the expected mnemonic pattern.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 6 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
