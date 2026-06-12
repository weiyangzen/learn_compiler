# Chunk Research: chunk_c90e6e0216e8_0001

Source path: `sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-64.c`
Line range: 1-4041

## Scope

This chunk is the opening generated data segment for the 64-bit x86 instruction decoder test table. It starts with the generator notice and then supplies 2017 `struct test_data` initializers for inclusion by `sources/linux/tools/perf/arch/x86/tests/insn-x86.c` inside `test_data_64[]`.

The content is table data, not standalone C logic. Each entry pairs raw instruction bytes with an expected decoded instruction length, expected Intel PT relative target value, optional Intel PT operation and branch classification strings, and an objdump-style assembly rendering.

## APIs and Data Shape

- The chunk relies on the `struct test_data` layout declared by `insn-x86.c`: `u8 data[MAX_INSN_SIZE]`, `int expected_length`, `int expected_rel`, `const char *expected_op_str`, `const char *expected_branch_str`, and `const char *asm_rep`.
- The generated file is included directly by `insn-x86.c`; it has no enclosing array declaration, no sentinel, and no local type definitions.
- Most entries leave `expected_op_str` and `expected_branch_str` as empty strings, which the harness maps to "no special Intel PT op/branch expectation".
- 55 entries in this line range carry non-empty op/branch expectations. These cover calls, returns, jumps, conditional jumps, and BND/notrack variants, using strings such as `call`, `ret`, `jmp`, `jcc`, `indirect`, `unconditional`, and `conditional`.
- The chunk includes duplicate-looking entries where multiple source mnemonics or aliases assemble to the same bytes, for example repeated `setb`/`setae`, repeated `tvcvtph2ps`, repeated PTWRITE forms, and repeated half-precision conversion cases. These are part of the generated coverage rather than local deduplication candidates.

## Instruction Coverage

- Early scalar/control and conditional encodings: `rdtsc`, `cmovno`, `cmove`, `setcc`, `vmread`, and `vmwrite`.
- AVX-512 mask register operations: `kand*`, `kandn*`, `knot*`, `kor*`, `kxnor*`, `kxor*`, `kadd*`, `kunpck*`, `kmov*`, `kortest*`, `ktest*`, and `kshift*`.
- MMX/SSE/AVX/EVEX vector moves, logical operations, conversions, and broadcasts: `movq`, `vmovdqa*`, `vmovdqu*`, `vpand*`, `vpor*`, `vpxor*`, `vcvt*`, `vpmov*`, `vpbroadcast*`, `vexpand*`, and `vcompress*`.
- AVX-512 integer/vector features: permutes, blends, conflict detection, gather/scatter, masked moves, `vp2intersect*`, `vpopcnt*`, variable shifts/rotates, `vpshld*`, `vpshrd*`, `vpternlog*`, `vplzcnt*`, `vscalef*`, `vrcp*`, `vrsqrt*`, and compare/classify operations.
- Dot-product, BF16, GFNI, VAES, VPCLMULQDQ, FMA, and 4FMAPS families: `vpdpbusd*`, `vpdpwssd*`, `vdpbf16ps`, `vcvtne*bf16`, `gf2p8*`, `vaes*`, `vpclmulqdq`, `vfmsub*`, `vfmadd*`, and 4-operand FMA encodings.
- MPX/bounds encodings: `bndmk`, `bndcl`, `bndcu`, `bndcn`, `bndmov`, `bndldx`, `bndstx`, plus BND-prefixed direct and indirect calls/jumps/returns.
- SHA extensions: `sha1rnds4`, `sha1nexte`, `sha1msg1`, `sha1msg2`, `sha256rnds2`, `sha256msg1`, and `sha256msg2` across register and memory addressing variants.
- Cache, state-save, PT, WAITPKG, direct-store, enqueue, CET, UINTR, PKU, and MSR-list related encodings: `clflushopt`, `clflush`, `clwb`, `cldemote`, `xsave*`, `xrstor*`, `ptwrite*`, `tpause`, `umonitor`, `umwait`, `movdiri`, `movdir64b`, `enqcmd*`, `incssp*`, `rdssp*`, `rstorssp`, `wrss*`, `wruss*`, `setssbsy`, `clrssbsy`, `endbr*`, `rdpkru`, `wrpkru`, `rdmsrlist`, `wrmsrlist`, `urdmsr`, and `uwrmsr`.
- AMX and tile encodings: `ldtilecfg`, `sttilecfg`, `tdpbf16ps`, `tdpbssd`, `tdpbsud`, `tdpbusd`, `tdpbuud`, `tileloadd*`, `tilestored`, `tilerelease`, and `tilezero`.
- AVX10/AVX512-FP16-style half precision coverage begins and dominates the later chunk: `vaddph`, `vaddsh`, `vcmple_oqph`, `vcomish`, many `vcvt*ph*`/`vcvt*sh*` conversions, complex half operations, half FMA/FMSUB/FNMADD/FNMSUB variants, `vfpclassph`, `vgetexp*`, `vgetmant*`, `vmax*`, `vmin*`, `vmovsh`, `vmovw`, `vmul*`, `vrcp*`, `vreduce*`, `vrndscale*`, `vrsqrt*`, `vscalef*`, `vsqrt*`, `vsub*`, and `vucomish`.
- Atomic and compare-exchange-add/prefetch/MSR-adjacent instructions near the end: `aadd`, `aand`, `aor`, `axor`, `cmp*xadd`, `prefetch*`, `prefetchit*`, and initial AVX-ne-conversion entries.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the including test harness:

- `test_data_set()` iterates through `test_data_64[]` until a sentinel added after the include in `insn-x86.c`.
- `test_data_item()` calls `insn_decode()` in 64-bit mode and compares `insn.length` against `expected_length`.
- The same item is passed to `intel_pt_get_insn()`, whose `op`, `branch`, and `rel` fields are compared against the table values after `get_op()` and `get_branch()` translate string expectations.

The only control-flow semantics represented inside this data are expectations for decoded instruction classification. Examples include ordinary and BND/notrack indirect calls and jumps, BND direct calls/jumps, BND `retq`, and BND conditional `jne`.

## State and Data Model

The chunk models decoder test cases as immutable constant data once included into `test_data_64[]`. The important state for each row is:

- Raw opcode/prefix/ModRM/SIB/displacement/immediate bytes, including legacy prefixes, REX, VEX, EVEX, operand-size and address-size overrides.
- Expected instruction byte length, ranging from short 2- or 3-byte encodings through 13-byte EVEX/address-size/immediate cases.
- Expected Intel PT operation/branch classification, usually empty, but set for branch-like instructions and some BND-prefixed control-flow forms.
- Expected relative target value, always `0` in this chunk.
- Textual assembly rendering used for diagnostics and traceability to generated objdump output.

The table intentionally stresses 64-bit addressing details: REX register extensions, `%r8` and high vector registers, SIB addressing with scale/index/base, `%rip`-relative prefetch instructions, absolute-looking displacement forms, 32-bit address-size override forms with `%eax`/`%ecx`, and compressed displacement/broadcast EVEX encodings.

## Dependencies

- Generated from `sources/linux/tools/perf/arch/x86/tests/insn-x86-dat-src.c` by `gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk`; the file header explicitly says not to edit it directly.
- Included by `sources/linux/tools/perf/arch/x86/tests/insn-x86.c` inside `const struct test_data test_data_64[]`.
- Depends on `insn-x86.c` for the `struct test_data` definition, sentinel row, iteration, and validation logic.
- Depends on `MAX_INSN_SIZE`, `u8`, `insn_decode()`, `INSN_MODE_64`, and `struct insn` from Linux x86 instruction decoder headers.
- Depends on Intel PT decoder APIs and enums through `intel_pt_get_insn()`, `struct intel_pt_insn`, `INTEL_PT_OP_*`, and `INTEL_PT_BR_*`.
- The assembly strings depend on the assembler/objdump output used at generation time; changes in disassembler spelling or operand formatting can alter generated text while preserving byte semantics.

## Risks

- Direct edits are fragile because this is generated include data. Manual changes can be overwritten by regeneration or diverge from `insn-x86-dat-src.c`.
- Entry field ordering is positional. A swapped length/op/branch/string field can still compile but make decoder failures hard to diagnose.
- Empty strings are semantically significant: the harness treats `NULL` or empty op/branch strings as expected zero classification. Replacing them with names, or vice versa, changes Intel PT validation.
- Many instruction families share opcodes and differ only by prefix, VEX/EVEX fields, map selection, W bit, vector length, or address-size override. Small byte changes can silently move a case to a different instruction.
- The table intentionally contains aliases and duplicate byte sequences. Deduplicating them would reduce coverage of source-level instruction spelling and generator behavior.
- Several entries exercise newer or obscure ISA extensions. Decoder support in both `insn_decode()` and `intel_pt_get_insn()` must stay aligned with these encodings for the perf test to remain useful.
- The line-range boundary cuts the generated table in the middle of an instruction-family run; this chunk is not a complete logical file or complete coverage family.

## Unresolved Cross-Chunk References

- The `test_data_64[]` array declaration appears before this include in `insn-x86.c`, and the terminating sentinel appears after the include. Neither is present in this chunk.
- The 32-bit companion table `insn-x86-dat-32.c` is outside this chunk and may contain related encodings used by the same test.
- The source generator input `insn-x86-dat-src.c` is outside this chunk; validating why duplicates or specific aliases appear requires checking that source.
- Lines after 4041 continue the AVX-ne-conversion sequence with `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, `vcvtneps2bf16`, and then additional entries such as `erets`/`eretu` and AMX complex tile cases.
- The high-level test harness and decoder implementation determine whether these bytes pass or fail; this chunk only supplies expectations.
