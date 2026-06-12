# Chunk Research: chunk_e06e2ac0cae1_0004

Source path: `sources/nasm/test/avx512f.asm`
Line range: 5264-7000

## Scope

This chunk is the final slice of NASM's `avx512f.asm` binary/source test fixture. The file is not ordinary assembly meant to execute as a program; it is a sequence of `testcase` macro invocations where the first argument is the expected encoded byte stream and the second argument is the NASM source form that should assemble to those bytes.

The requested range starts inside the `vpsllvd` family and runs through the physical end of the file. It contains 1,737 `testcase` rows: 1,714 EVEX encodings beginning with `0x62`, 16 VEX.128/256 encodings beginning with `0xc5`, and 7 three-byte VEX encodings beginning with `0xc4`. No new macros, labels, sections, data directives outside `testcase`, or executable control-flow constructs are defined in this range.

The visible instruction coverage is broad AVX-512F tail coverage: vector integer shifts and rotates, subtract/xor/unpack/test/ternary logic, approximate reciprocal and reciprocal-square-root operations, scatter forms, shuffles and permutes, square root/subtract/compare/unpack floating-point forms, narrowing moves, conversion forms to and from unsigned integer GPRs, scale/fixup/round instructions, mask-register operations, compressed stores, extract and move forms, and final `vpermi2*` permutes.

## APIs And Data Defined

- The only local "API" used by this range is the `testcase` macro defined near the top of the file. Each row provides two parallel test artifacts: expected bytes for `BIN` mode and assembly source for `SRC` mode.
- The chunk does not define public symbols. Its data surface is the set of instruction encoding examples consumed by the NASM test harness.
- Most rows exercise high register numbers (`zmm30`, `zmm29`, `zmm28`, `xmm30`, `ymm31`, `r8`, `r13d`, `r14`) to force EVEX/VEX extension bits and ModRM/SIB encodings.
- Memory operands intentionally cover common addressing shapes: `[rcx]`, `[rax+r14*8+0x123]`, `[rdx+positive-boundary]`, `[rdx-negative-boundary]`, scaled indexed scatter operands such as `[r14+ymm31*8+0x7b]`, and broadcast forms such as `DWORD [rcx]{1to16}` or `QWORD [rcx]{1to8}`.
- Many families include the same canonical variants: unmasked register form, `{k7}` merge masking, `{k7}{z}` zero masking, full-width memory, broadcast memory, compressed disp8 boundary, and full disp32 fallback.
- Immediate-bearing families use values such as `0xab` and `0x7b` to cover immediate placement after ModRM/SIB/displacement bytes. This appears in shift immediates, shuffles, ternary logic, align, rounding, fixup, and rotate forms.
- Scalar floating-point forms cover XMM operands plus `{sae}` or rounding/exception-control variants where the instruction allows them.
- Mask-register operations at lines 6612-6634 cover `kandw`, `kandnw`, `korw`, `kxnorw`, `kxorw`, `knotw`, `kortestw`, `kshiftrw`, `kshiftlw`, `kmovw`, and `kunpckbw`.
- The final visible families are `vpermi2d`, `vpermi2q`, `vpermi2ps`, and `vpermi2pd`, ending exactly at line 7000 with a broadcast-memory `vpermi2pd` test.

Major instruction-family blocks in this range include:

- Integer shifts and arithmetic/logical vector operations: `vpsllvd`, `vpsllvq`, `vpsrad`, `vpsraq`, `vpsravd`, `vpsravq`, `vpsrld`, `vpsrlq`, `vpsrlvd`, `vpsrlvq`, `vpsubd`, `vpsubq`, `vpxord`, and `vpxorq`.
- Vector test, unpack, and ternary logic: `vptestmd`, `vptestmq`, `vpunpckhdq`, `vpunpckhqdq`, `vpunpckldq`, `vpunpcklqdq`, `vpternlogd`, and `vpternlogq`.
- Approximate math and standard FP operations: `vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vsub*`, `vucomis*`, `vunpck*`, `vscalef*`, `vfixupimm*`, and `vrndscale*`.
- Permute, shuffle, align, extract, and move families: `vshuf*`, `vshuff*`, `vshufi*`, `vpermq`, `vpermpd`, `vpermt2*`, `vpermi2*`, `valignq`, `vextract*`, `vmovap*`, `vmovdqa*`, `vmovdqu*`, `vmovup*`, and `vpcompressq`.
- Conversion and narrowing forms: `vpmov*` signed/unsigned narrowing stores, `vcvtps2ph`, `vcvtsd2usi`, `vcvtss2usi`, `vcvtusi2sd`, `vcvtusi2ss`, `vcvttpd2udq`, `vcvttps2udq`, `vcvttsd2usi`, and `vcvttss2usi`.
- Rotate forms: `vprolvd`, `vprold`, `vprolvq`, `vprolq`, `vprorvd`, `vprord`, `vprorvq`, and `vprorq`.

## Control Flow

There is no runtime branch or loop inside this chunk. Control flow is supplied externally by the NASM test infrastructure and by the preprocessor conditions in the `testcase` macro:

1. The test is assembled with `-DSRC` to assemble the instruction operand forms in the second macro argument.
2. The same file may be assembled with `BIN` semantics so the macro emits the first argument as raw `db` bytes.
3. The test harness compares the assembler output for each source instruction against the expected bytes or uses the file as a corpus for encoding/disassembly validation.

The chunk's effective control-flow role is therefore table-driven. Every `testcase` row is an independent assertion that a specific NASM parser and encoder path chooses the exact EVEX/VEX prefix, opcode, ModRM/SIB, displacement, immediate, mask, broadcast, rounding, and SAE bits shown in the byte list.

## State And Data Effects

- The chunk has no mutable state and performs no runtime memory or register writes by itself.
- In `BIN` mode, rows emit bytes into the output binary through the `testcase` macro.
- In `SRC` mode, rows are assembled as instructions, but the file is a test artifact; the instructions are not organized into a callable routine and are not intended to execute safely.
- The meaningful state is test oracle state: the byte vectors encode expected assembler behavior for AVX-512F forms.
- Addressing operands such as `[rdx+0x1fc0]`, `[rdx+0x2000]`, `[rdx-0x2000]`, and `[rdx-0x2040]` are not runtime memory contracts here. They are chosen to test compressed displacement scaling and the transition from disp8 to disp32 encodings.
- Mask registers (`k1`, `k7`) and high vector/GPR registers are similarly encoding probes rather than runtime liveness assumptions.

## Dependencies

- The chunk depends on the `testcase` macro and `bits 64` directive defined earlier in `sources/nasm/test/avx512f.asm`.
- The file header states that the testcases were converted from GNU binutils GAS AVX-512F Intel-syntax tests by `gas2nasm.py`; the expected byte streams therefore depend on the original GAS corpus and the conversion script's fidelity.
- NASM's parser and encoder must support AVX-512F syntax including EVEX masks, zeroing masks, `{sae}`, rounding controls, broadcasts, compressed displacements, high vector registers, high GPRs, and opmask instructions.
- The test harness depends on the header directive `;Testname=avx512f; Arguments=-fbin -oavx512f.bin -O0 -DSRC; Files=stdout stderr avx512f.bin` outside this range to know how to run the file.
- For semantic interpretation, instruction definitions live outside this file in NASM's x86 instruction tables and encoder implementation. This chunk only supplies expected examples.

## Risks And Invariants

- The core invariant is exact byte/source pairing. A one-byte change can make a valid instruction assert the wrong EVEX prefix field, opcode map, ModRM register, displacement size, immediate placement, mask, broadcast, or rounding bit.
- Line order is part of maintainability rather than runtime behavior. The file is grouped by instruction family; moving rows will usually not change assembly output but can make comparison against the upstream GAS-derived corpus harder.
- The requested range begins in the middle of the `vpsllvd` block. A chunk-local family summary would miss earlier `vpsllvd` register and `[rcx]` forms unless it accounts for the previous chunk.
- Some duplicated-looking rows are likely intentional. The scatter blocks include duplicate byte/source pairs for first examples, so duplicate detection must not blindly delete them.
- Many boundary displacements are deliberately paired around EVEX compressed displacement limits. For example full-vector `ZWORD` forms use much larger scaled boundaries than scalar/broadcast `DWORD` or `QWORD` forms. Normalizing these constants would weaken the test.
- Register choices are deliberate. Replacing `zmm30`, `zmm29`, `zmm28`, `ymm31`, `r14`, `r13d`, or `r8` with lower registers can remove coverage for EVEX/VEX extension bits.
- The `vpmov*` families appear twice: first as compact register-to-register or register-to-memory narrowing examples, then later with expanded memory displacement coverage. These are complementary test blocks, not accidental repetition.
- The file ends without a special terminator after line 7000. Any appended tests would become part of the same macro-driven corpus and should preserve the expected-byte/source pairing style.

## Unresolved Cross-Chunk References

- Lines before 5264 contain the `testcase` macro, file-level run directive, source provenance comments, `bits 64`, and the beginning of the `vpsllvd` instruction family.
- Earlier chunks contain the AVX-512F arithmetic, comparison, conversion, mask, load/store, and other instruction families needed for a complete per-file view.
- NASM's actual AVX-512 encoder tables and parser code are outside this source file; this chunk cannot prove why a byte sequence is correct beyond documenting the expected oracle.
- The original binutils GAS test file and `gas2nasm.py` conversion behavior are outside this chunk, so upstream intent for duplicate scatter rows or family ordering is inferred from the local pattern.
- Because this is the final chunk of the file, there is no following source range after line 7000; unresolved context is all backward or external rather than forward within this file.
