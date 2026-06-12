# Chunk Research: chunk_35a9ce242915_0002

Source path: `sources/valgrind/none/tests/arm64/atomics_v81.c`
Line range: 4158-7590

## Scope

This chunk is the final, generated-style portion of the ARMv8.1 atomic instruction test program. It lives inside `test_atomics()` for almost the whole range, starts in the middle of the `CASLB` byte-release test matrix, then continues through the remaining halfword compare-and-swap tests, all pair compare-and-swap tests, cleanup, and `main()`.

The chunk contains no new macros, typedefs, or helper functions. Its executable surface is a dense sequence of `printf` section labels and calls to the pre-existing `ATOMIC_TEST_CAS` and `ATOMIC_TEST_CASP` macros. These macros expand to inline AArch64 assembly, seed memory, run one atomic instruction, reload memory, and print a failure when the observed memory result does not match the expected swap/no-swap behavior.

## APIs And Entry Points

- `test_atomics()` continues from earlier chunks and remains the core test driver. In this line range it executes compare-and-swap instruction matrices and releases both heap buffers used by the test.
- `main()` is fully visible at the end of the chunk. It calls `test_atomics()` and returns `0`.
- The visible macro APIs used here are:
  - `ATOMIC_TEST_CAS(instruction, rsz, base_addr, mem_val_, rs_, rt_, dsz)` for single-location CAS tests. In this chunk it is used 1,016 times.
  - `ATOMIC_TEST_CASP(instruction, rsz, base_addr, mem_val0_, mem_val1_, rs0_, rs1_, rt0_, rt1_)` for pair CAS tests. In this chunk it is used 1,408 times.

Instruction families covered in this chunk:

- Single-register byte/halfword CAS via `ATOMIC_TEST_CAS`: the tail of `caslb`, then full `cash`, `casah`, `casalh`, and `caslh` sections.
- Pair 32-bit CAS via `ATOMIC_TEST_CASP`: `casp`, `caspa`, `caspal`, and `caspl` using `w8/w9` as compare registers and `w10/w11` as replacement registers.
- Pair 64-bit CAS via `ATOMIC_TEST_CASP`: `casp`, `caspa`, `caspal`, and `caspl` using `x8/x9` as compare registers and `x10/x11` as replacement registers.

## Control Flow

The control flow is intentionally linear:

1. The range starts inside the `CASLB <Ws>, <Wt>, [<Xn|SP>]` section, completing the remaining value-pattern combinations for the byte-sized release CAS instruction.
2. It runs four halfword single-CAS sections: `CASH`, `CASAH`, `CASALH`, and `CASLH`.
3. It calls `free(mem)` after all single-address CAS tests finish.
4. It allocates `memp = malloc(sizeof(ULong) * 2)` for pair CAS tests.
5. It runs 32-bit pair CAS sections for no ordering suffix, acquire, acquire-release, and release forms.
6. It runs the same four pair CAS ordering forms for 64-bit registers.
7. It calls `free(memp)`, exits `test_atomics()`, and `main()` invokes `test_atomics()`.

There are no loops or branches in the source text. Branching is inside the macro expansions: each macro computes whether the compare value should match the seeded memory, executes the instruction, then checks either the swap result or no-swap result.

## State And Data Effects

The chunk operates on two heap buffers created in `test_atomics()`:

- `mem` is a single `ULong *` allocated before this chunk. The visible single-CAS calls reuse it as the target address and then release it with `free(mem)`.
- `memp` is allocated inside this chunk as two `ULong` slots and is used by all pair-CAS calls. It is released with `free(memp)` before `test_atomics()` returns.

Each `ATOMIC_TEST_CAS` call resets memory before executing the instruction. The macro moves the base address into `x5`, stores `mem_val` at `[x5]`, moves the compare operand into `w11`, moves the replacement operand into `w12`, executes the instruction string, reloads the resulting memory, and checks only the data-size mask supplied by the call. In this chunk that mask is `0xFF` for the byte-sized tail of `caslb` and `0xFFFF` for halfword `cash/casah/casalh/caslh`.

Each `ATOMIC_TEST_CASP` call resets two adjacent memory words before executing the instruction. The macro stores `mem_val0` and `mem_val1` with `stp`, loads compare operands into register pair `w8/w9` or `x8/x9`, loads replacement operands into `w10/w11` or `x10/x11`, executes the pair CAS instruction, reloads both memory words with `ldp`, and validates that both compare operands matched before expecting a swap.

The test patterns are constants defined before this chunk. Visible uses include `ALL5s_32`, `MOST5s_32`, `ALLas_32`, `MOSTas_32`, `ALLfs_32`, `MOSTfs_32`, `UP_32`, `DOWN_32`, `PI_32`, `E_32`, and their 64-bit pair-test counterparts. The single-CAS sections use three-call groups for each memory/compare/replacement pattern: compare mismatch with zero memory, compare mismatch with zero compare, and compare match with equal memory/compare values. The pair-CAS sections use analogous paired values for low/high halves.

## Dependencies

- Requires an AArch64 compiler and assembler that accept ARMv8.1 atomic instructions. The compile note near the top of the file uses `aarch64-linux-gnu-gcc -march=armv8.1-a`.
- Depends on standard C library facilities from headers outside this chunk: `printf`, `malloc`, `free`, and `strcmp`.
- Depends on local typedefs and macros declared before this chunk: `ULong`, `Int`, `ATOMIC_TEST_CAS`, `ATOMIC_TEST_CASP`, and all test-pattern constants.
- Depends on GCC-style extended inline assembly and register names. The macros hard-code registers `x5`, `x8`-`x14`, and their `w` aliases, and include a `"memory"` clobber.
- Semantically depends on the target instruction definitions for ARMv8.1 CAS/CASP acquire, release, and acquire-release variants. The chunk validates data-result behavior, not memory-ordering behavior.

## Risks And Invariants

- The chunk is extremely repetitive, so copy/paste drift is the main maintenance risk. A wrong instruction mnemonic, mask, register width token, or pattern constant could compile but test the wrong case.
- The single-CAS macro computes swap eligibility with full `ULong` equality before checking a masked result. For byte and halfword instructions this remains correct for the visible cases because the pattern constants are chosen so equality/mismatch is deliberate, but future high-bit-only cases would need care.
- `mem` and `memp` allocation results are not checked for `NULL`. This is consistent with a small test program but is still a possible failure mode outside normal test conditions.
- Pair-CAS tests require appropriate alignment for paired atomic memory operands. `malloc(sizeof(ULong) * 2)` should provide sufficient alignment for `ULong`, but the exact architectural pair-atomic alignment expectation is an external assumption.
- The visible tests validate final memory contents only. They do not verify that compare registers are updated with the loaded old value after a failed compare, and they do not directly validate acquire/release ordering semantics.
- Output volume is large: every macro invocation prints before/after state, with failures embedded in the printed stream. Test harnesses must compare or filter this output accordingly.

## Unresolved Cross-Chunk References

- The chunk starts after the `CASLB` section heading and initial `caslb` cases. Lines before 4158 contain the beginning of `CASLB`, including the simple 0/1 cases and earlier pattern groups.
- Definitions for `ATOMIC_TEST_CAS`, `ATOMIC_TEST_CASP`, typedefs, includes, and test-pattern constants are outside this chunk near the top of the file.
- The allocation of `mem` happens before this chunk; only its later use and `free(mem)` are visible here.
- Earlier chunks contain all load-add/load-clear/load-eor tests and earlier CAS sections. This chunk only documents the tail of the file and should be merged with prior chunk reports for a complete per-file view.
