# Chunk Research: chunk_c50ca4a13a8d_0002

Source path: `sources/nasm/test/avx512f.asm`
Line range: 1768-3515

## Scope

This chunk is part of NASM's AVX-512F assembly regression input. It contains 1,748 `testcase` macro invocations. Each line pairs an expected EVEX byte sequence with the Intel-syntax source instruction that should assemble to those bytes when `SRC` is defined, or emit those bytes directly when `BIN` is defined.

The file-level setup visible outside this chunk defines:

- `testcase` macro: under `BIN`, emits `db` bytes from the first argument; under `SRC`, emits the assembly instruction from the second argument.
- `bits 64`: all addressing and register forms in this chunk assume x86-64 mode.

## APIs and Data Forms

The local "API" used by every line is:

```asm
testcase { expected-bytes }, { instruction-operands }
```

The chunk exercises AVX-512F encoder support for:

- Scalar and packed floating-point compares: `vcmple_oqsd` continuation, `vcmp*_sd`, `vcmpss`, and the `vcmp*ss` predicate aliases.
- Unordered/ordered/equal/less/greater compare predicate aliases, including immediate predicate forms such as `vcmpss ...,0xab` and `...,0x7b`.
- Scalar unordered compare instructions: `vcomisd`, `vcomiss`.
- Masked memory compression/expansion: `vcompresspd`, `vcompressps`, `vexpandpd`, `vexpandps`.
- Floating/integer conversions: `vcvtdq2pd`, `vcvtdq2ps`, `vcvtpd2dq`, `vcvtpd2ps`, `vcvtpd2udq`, `vcvtph2ps`, `vcvtps2dq`, `vcvtps2pd`, `vcvtps2ph`, `vcvtps2udq`, `vcvtsd2si`, `vcvtsd2ss`, `vcvtsi2sd`, `vcvtsi2ss`, `vcvtss2sd`, `vcvtss2si`, `vcvttpd2dq`, `vcvttps2dq`, `vcvttsd2si`, `vcvttss2si`, `vcvtudq2pd`, and `vcvtudq2ps`.
- Division: `vdivpd`, `vdivps`, `vdivsd`, `vdivss`.
- Extract forms: `vextractf32x4`, `vextractf64x4`, `vextracti32x4`, `vextracti64x4`, `vextractps`.
- FMA families through most of `vfnmsub132ps`: `vfmadd*`, `vfmaddsub*`, `vfmsub*`, `vfmsubadd*`, `vfnmadd*`, and the start of `vfnmsub132*`.

Operand forms covered include:

- High-numbered vector registers: mostly `zmm30`, `zmm29`, `zmm28`, plus scalar `xmm30`, `xmm29`, `xmm28` and selected `ymm`/`xmm` conversion forms.
- Opmask registers and zeroing: `{k7}`, `{k7}{z}`, and compare destinations such as `k5{k7}`.
- Rounding and exception suppression decorators: `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Memory widths and broadcasts: `DWORD`, `QWORD`, `YWORD`, `ZWORD`, `{1to8}`, and `{1to16}`.
- EVEX compressed displacement edge cases, including positive and negative one-byte displacement limits and the first cases that require full displacement encoding: examples include `rdx+0x1fc`, `rdx+0x200`, `rdx-0x200`, `rdx-0x204`, `rdx+0x3f8`, `rdx+0x400`, `rdx-0x400`, `rdx-0x408`, `rdx+0x1fc0`, `rdx+0x2000`, `rdx-0x2000`, and `rdx-0x2040`.
- SIB addressing via `[rax+r14*8+0x123]`.
- General-purpose conversion sources/destinations including `eax`, `ebp`, `r13d`, `rax`, and `r8`.

## Control Flow

There is no runtime control flow in this chunk. The assembly source is a flat sequence of macro invocations. Effective behavior is controlled by compile-time preprocessor symbols:

- With `BIN`, each `testcase` emits only the expected byte list.
- With `SRC`, each `testcase` emits the corresponding instruction source.

The regression harness can compare the binary assembled from source instructions against the byte stream emitted from expected bytes. Any control flow is external to this file, in the NASM test driver.

## State

This chunk does not define labels, storage, mutable variables, or runtime state. Architectural registers and memory references are operands for assembler encoding tests only; they are not intended to execute as a coherent program.

Important encoded state dimensions under test:

- EVEX prefix fields for vector length, masking, broadcast/rounding, high registers, and opcode-map selection.
- Predicate immediates for compare aliases and generic compare instructions.
- ModRM/SIB/displacement encoding choices, especially EVEX tuple-type compressed displacement scaling.
- Register-size selection for integer conversion instructions.

## Dependencies

Internal dependencies:

- The `testcase` macro and `bits 64` directive defined near the top of `sources/nasm/test/avx512f.asm`.
- NASM parser and encoder support for AVX-512F Intel syntax, EVEX decorators, opmask syntax, broadcast syntax, and x86-64 addressing.

External/provenance dependencies visible from the file header:

- The test data was converted from GNU binutils GAS AVX-512F Intel-syntax tests.
- The surrounding NASM test infrastructure is expected to assemble this file in both source and byte-emission modes using the header arguments: `-fbin -oavx512f.bin -O0 -DSRC`.

## Risks and Edge Cases

- The range starts in the middle of the `vcmple_oqsd` group. Lines 1764-1767, outside this chunk, contain the register, `{sae}`, `[rcx]`, and SIB forms for that same instruction; this chunk only contains the trailing displacement boundary forms.
- The range ends in the middle of the `vfnmsub132ps` group. Lines 3516-3523, outside this chunk, continue its `ZWORD` and broadcast displacement boundary cases.
- Many cases intentionally differ by one EVEX prefix bit or displacement encoding size. Mechanical edits or reformatting can silently invalidate byte expectations.
- Duplicate-looking compare cases are intentional for alias coverage. For example, some aliases map to the same predicate immediate and byte sequence, so deduplication would weaken the test.
- EVEX compressed displacement boundaries depend on tuple type and element width. The same textual displacement threshold is not valid across all instruction classes.
- Scalar conversion instructions mix GPR widths and EVEX rounding decorators; parser ambiguity around `DWORD`/`QWORD` memory operands and 32-bit versus 64-bit GPRs is part of the coverage.

## Unresolved Cross-Chunk References

- Preceding chunk: completes earlier compare predicate groups and contains the first four `vcmple_oqsd` forms immediately before line 1768.
- Following chunk: completes `vfnmsub132ps`, then likely continues the remaining negative FMA/subtract scalar and packed groups.
- File-level merged research should connect this chunk with the top-level macro definition, test invocation contract, and any generated-report conventions for NASM test files.
