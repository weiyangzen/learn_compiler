# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/struct_move_3.c

## Purpose
- This testcase exercises moving aggregate vector-valued structs through registers, memory, and element updates so the backend proves it can preserve SVE-compatible layout and register allocation across struct copies.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Macro-generated coverage is driven by `TEST_TYPE`, which expands the same source idea across multiple data widths, types, or operand variants.
- Key data structures/types are custom vector or aggregate typedefs such as `vnx64qi`, `vnx32hi`, `vnx16si`, `vnx8di`, `vnx32hf`, `vnx16sf`, `vnx8df`, used to force a particular SVE or mixed NEON/SVE ABI shape.

## Control Flow
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.
- Several helper functions intentionally perform register-to-register moves, constant indexed field updates, and variable indexed field updates so the backend is forced to preserve aggregate layout through multiple access patterns.

## Dependencies
- Compilation options encoded in the testcase: `-O -msve-vector-bits=256 -mbig-endian --save-temps`.
- DejaGNU mode selection comes from `{ dg-do assemble { target aarch64_asm_sve_ok } }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The integration point is the AArch64 vector ABI and move/permute lowering for aggregate vector structs, including register assignment constraints expressed through inline asm operands.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.
- Assemble-only coverage proves instruction selection but does not directly check runtime correctness, so semantic regressions could pass if they still produce the expected mnemonic pattern.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 98 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
