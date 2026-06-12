# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvhaddw-2.c

## Purpose
This file is the unsigned companion to `lasx-xvhaddw-1.c`. It validates horizontal add-and-widen behavior when source lanes are interpreted as unsigned values, covering byte-to-halfword, halfword-to-word, word-to-doubleword, and doubleword-to-quadword style progressions.

## Important APIs/Data Structures
- `__lasx_xvhaddw_hu_bu`: horizontal add unsigned bytes into widened halfwords.
- `__lasx_xvhaddw_wu_hu`: horizontal add unsigned halfwords into widened words.
- `__lasx_xvhaddw_du_wu`: horizontal add unsigned words into widened doublewords.
- `__lasx_xvhaddw_qu_du`: horizontal add unsigned doublewords into widened quadword-form results.
- All values are held in `__m256i`, with packed data written through casted `unsigned long *` stores to define exact lane contents.
- `ASSERTEQ_64(__LINE__, expected, actual)` remains the only validation interface.

## Control Flow
The program is a linear progression of case blocks. It starts with `hu_bu` cases, then moves to `wu_hu`, then `du_wu`, and ends with `qu_du`. Each block fully repopulates both operands and the expected result before calling a single intrinsic and asserting equality, so there is no inter-case dependency besides reuse of stack variables.

## Dependencies
- `lasxintrin.h` supplies the unsigned `xvhaddw` intrinsic declarations and vector type definitions.
- `../simd_correctness_check.h` supplies the equality assertion macro.
- The DejaGnu option line enables LASX code generation and suppresses warning noise around the raw-memory setup style used by the test.

## Integration Points
- The file integrates with GCC's target testsuite as a runtime semantic check for unsigned widening horizontal additions.
- It complements the signed variant by verifying that zero extension, carry behavior across adjacent-lane sums, and intrinsic-to-instruction mapping stay correct for unsigned suffixes.
- Because the tested suffixes differ only slightly from the signed forms, this file is useful for catching backend table or builtin-binding mistakes where signed and unsigned variants could be confused.

## Risks
- Unsigned semantics are encoded only in the intrinsic names and expected hexadecimal outputs; the source provides no narrative hint about where zero extension matters.
- Large portions of the file expect zero outputs from sparse or zero-filled inputs, so some arithmetic-path bugs may remain hidden unless they affect those exact patterns.
- As with the other LASX tests, the setup relies on pointer punning into vector objects and would be fragile without the explicit aliasing-related compiler option.
- The final `qu_du` cases are hard to interpret at a glance because the conceptual widened result exceeds the granularity of the 64-bit stores used to author expectations.

## Test/Build Signals
- Compile-time signal: GCC must accept and lower the four unsigned `xvhaddw` families when built with `-mlasx`.
- Runtime signal: every intrinsic call is followed by a full-vector equality check, with the failing source line available from the assertion macro.
- Coverage signal: the file walks the unsigned widening ladder from `hu_bu` through `qu_du`, providing complementary coverage to the signed `xvhaddw` test file.
