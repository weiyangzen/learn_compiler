# Chunk Research: chunk_a17a041f3762_0001

Source path: `sources/nasm/travis/test/avx512f.asm`
Line range: 1-1767

## Scope

This chunk is the opening slice of NASM's generated AVX-512F encoding test file. Lines 1-9 identify the test as `avx512f`, declare the binary-output invocation (`-fbin -oavx512f.bin -O0 -DSRC`), and record that the cases were converted from the GNU binutils GAS Intel-syntax AVX-512F test by `gas2nasm.py`.

The executable assembly structure is minimal: lines 11-18 define a two-argument `testcase` macro, line 21 selects `bits 64`, and lines 23-1767 expand 1,745 `testcase` invocations. Each invocation pairs an expected byte sequence with one AVX-512F instruction spelling. The chunk covers arithmetic/addition, alignment, blend, broadcast, packed compare predicate families for `pd` and `ps`, and the beginning of scalar double compare predicate families. It ends in the middle of the `vcmple_oqsd` group.

## APIs And Data Defined

- Public macro API: `%macro testcase 2` accepts expected bytes as `%1` and source instruction text as `%2`.
- Conditional output modes:
  - When `BIN` is defined, `testcase` emits `db %1`, creating the reference byte stream directly from the listed hex bytes.
  - When `SRC` is defined, `testcase` emits `%2`, asking NASM to encode the instruction and allowing the harness to compare the assembled output against the reference bytes.
- Architecture mode: `bits 64` makes every following instruction test x86-64 encodings, including high register names such as `zmm30`, `zmm29`, `zmm28`, `xmm30`, `k5`, and `k7`.
- Test data shape: every testcase is a single macro call containing a brace-wrapped byte list and a brace-wrapped instruction. Visible encodings are EVEX-heavy and start mostly with `0x62`.

Visible mnemonic groups and line spans:

- `vaddpd`, `vaddps`, `vaddsd`, `vaddss`: lines 23-82.
- `valignd`: lines 83-97.
- `vblendmpd`, `vblendmps`: lines 98-125.
- `vbroadcastf32x4`, `vbroadcastf64x4`, `vbroadcasti32x4`, `vbroadcasti64x4`, `vbroadcastsd`, `vbroadcastss`: lines 126-177.
- Packed double compares: generic `vcmppd` and named predicates from `vcmpeqpd` through `vcmptrue_uspd`: lines 178-837.
- Packed single compares: generic `vcmpps` and named predicates from `vcmpeqps` through `vcmptrue_usps`: lines 838-1497.
- Scalar double compares: generic `vcmpsd` and named predicates from `vcmpeqsd` through the first four `vcmple_oqsd` cases: lines 1498-1767.

The cases exercise operand and encoding variants including unmasked and masked vector destinations, `{k7}` merge masks, `{k7}{z}` zeroing masks, `{rn-sae}`/`{ru-sae}`/`{rd-sae}`/`{rz-sae}` rounding controls, `{sae}` suppression, immediate predicates such as `0xab` and `0x7b`, memory operands, compressed displacement boundaries, and broadcast forms such as `{1to8}` and `{1to16}`.

## Control Flow

There is no branch-like runtime control flow. The only control logic is NASM preprocessor control inside `testcase`:

1. The test harness invokes NASM with either `-DBIN`, `-DSRC`, or another configured define set.
2. For each `testcase`, the preprocessor conditionally emits the expected bytes, the instruction source, or both if both symbols are defined.
3. NASM assembles the resulting stream in 64-bit mode.
4. The surrounding NASM test infrastructure compares outputs such as `stdout`, `stderr`, and `avx512f.bin` according to the `;Testname=` metadata.

Within the data sequence, control is linear and ordering matters only as a byte-for-byte expected-output sequence. The chunk starts at the file header and macro definition, so later chunks depend on this macro remaining in scope.

## State And Data Effects

- The chunk does not define labels, storage symbols, sections, relocations, external symbols, or callable routines.
- In `BIN` mode it contributes literal bytes to the output stream via `db`.
- In `SRC` mode it contributes assembled AVX-512F instructions whose machine bytes should match the corresponding literal byte lists.
- The implicit state is assembler mode and preprocessor state: `bits 64`, the presence of `BIN`/`SRC`, and the active `testcase` macro.
- Register and memory operands are test syntax, not runtime state setup. Memory references such as `[rcx]`, `[rax+r14*8+0x123]`, and `[rdx-0x2040]` are never executed here; they are only used to force specific ModRM/SIB/displacement encodings.
- Repeated compare predicate blocks intentionally duplicate some semantic aliases or named forms with the same immediate predicate byte, so duplicate-looking byte patterns are part of the corpus.

## Dependencies

- NASM preprocessor and assembler syntax: `%macro`, `%ifdef`, `%endif`, `db`, `bits 64`, EVEX register names, opmask syntax, rounding/SAE decorators, compressed broadcast memory decorators, and size names such as `ZWORD`, `YWORD`, `OWORD`, `QWORD`, and `DWORD`.
- The NASM test harness reads the leading `;Testname=avx512f` metadata and supplies command-line arguments/defines. The visible metadata says this test is assembled as a flat binary with `-O0 -DSRC`.
- The expected byte sequences come from a converted GAS testcase. Correctness depends on the converter preserving byte order, operand order, immediate values, decorator syntax, and memory-size annotations.
- The chunk is part of a 7,000-line source file. Later chunks reuse the macro and mode established here; this first chunk is not an independent whole-file test unless assembled with only lines 1-1767.
- Instruction acceptance and encoding depend on NASM's AVX-512F instruction tables outside this file. This file is a consumer/regression test for those tables, not the implementation.

## Risks And Invariants

- The central invariant is one-to-one agreement between each instruction spelling and its expected byte list. A change to either side can invalidate the regression test even if the assembly still parses.
- `testcase` must preserve its conditional dual-output behavior. Changing `BIN`/`SRC` handling would affect the entire file, not only this chunk.
- `bits 64` is required for these operand forms and high-register encodings. Removing or moving it would change parse/encoding behavior for all following cases.
- Memory displacement cases intentionally test compressed displacement thresholds, for example `ZWORD [rdx+0x1fc0]` versus `ZWORD [rdx+0x2000]`, `QWORD [rdx+0x3f8]` versus `QWORD [rdx+0x400]`, and negative boundary pairs. These are easy to break with formatting or size-annotation edits.
- Decorator placement is part of the parser surface: `{k7}`, `{z}`, `{sae}`, rounding controls, and broadcast decorators must stay attached to the correct operands.
- Many compare predicate groups appear in repeated 14-, 16-, or 28-case patterns. The repetition is intentional and should not be deduplicated mechanically; it tests aliases and immediate predicate encodings.
- The chunk boundary at line 1767 cuts through the `vcmple_oqsd` group, so validating group completeness inside this chunk alone would produce a false failure.
- Because source comments say the file was converted from GAS, manual edits risk diverging from the upstream test corpus and from `gas2nasm.py`'s generated style.

## Unresolved Cross-Chunk References

- Lines after 1767 continue the `vcmple_oqsd` cases that started at line 1764; line 1768 begins the remaining displacement-boundary cases for that predicate.
- The rest of the scalar double predicate family, scalar single compare tests, and later AVX-512F instruction groups are outside this chunk.
- The file-level end state, including whether any macros are undefined or whether additional modes/sections appear later, cannot be confirmed from this slice.
- The generated `avx512f.bin` comparison behavior is controlled by the broader NASM travis/test harness, which is outside this source chunk.
- The implementation under test, NASM's AVX-512F parser/encoder tables, is outside this file; this chunk only exposes the regression expectations those components must satisfy.
