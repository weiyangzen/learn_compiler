## `sources/llvm-project/llvm/test/MC/ARM/neon-vst-encoding.s`
ARM-mode NEON encoder test for `vst1`/`vst2`/`vst3`/`vst4`, run with `llvm-mc -mcpu=cortex-a8 -triple armv7-apple-darwin -show-encoding | FileCheck`. It stresses element widths, structure sizes, alignment qualifiers, writeback/register post-increment forms, lane stores, alias suffixes (`p8`, `u8`, `f32`), and a legacy accepted syntax `[r0, :64]`. Integration-wise this is a broad assembler/parser/encoder regression net for advanced NEON store syntax; main study risk is the dense combinatorics, where small parser or bitfield changes can silently break only one addressing/alignment variant.

## `sources/llvm-project/llvm/test/MC/ARM/neon-vswp.s`
Minimal ARM-mode encoding check for `vswp d1, d2` and `vswp q1, q2` under Cortex-A8 Darwin. The file’s only important symbols are the two register-class variants and their exact encodings. Its role is narrow but useful: it pins scalar-vs-quad register-class selection for a simple NEON permutation instruction with low maintenance risk.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-abs-encoding.s`
Thumb-2 NEON unary-op test for `vabs.*` and saturating `vqabs.*` across `d` and `q` registers, with `.code 16` and `thumb-unknown-unknown`. Key configuration is the Thumb target plus element-type suffixes (`s8/s16/s32/f32`) that drive distinct opcodes. This integrates with the Thumb NEON encoder path; study focus is how lane width and `d`/`q` register width map into the high opcode bits.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-absdiff-encoding.s`
Thumb-2 NEON test for absolute-difference families: `vabd`, widening `vabdl`, accumulate `vaba`, and widening accumulate `vabal`. It covers signed/unsigned/f32 type selection, `d` vs `q` forms, and widening input/output register shape changes. Integration role is to lock down several related opcode families sharing similar field layouts; risk is confusion between plain, long, and accumulate encodings.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-add-encoding.s`
Thumb-2 NEON add-family regression set covering plain add, widening add (`vaddl`/`vaddw`), halving/rounding-halving add, saturating add, and narrowing high-half add (`vaddhn`/`vraddhn`). Important visible knobs are signedness, element width, `d`/`q` register class, and long/narrow result type transitions. This is a core arithmetic encoder test with broad ISA surface; study it as a map of how related arithmetic mnemonics reuse encoding structure.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-bitcount-encoding.s`
Thumb-2 NEON test for unary bit-count style operations: `vcnt.8`, `vclz.i*`, and `vcls.s*`. It exercises both `d` and `q` encodings and shows that element-size suffixes change opcode fields even for logically similar ops. Its integration role is straightforward parser/encoder coverage for “vector integer unary” instructions with low ambiguity.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-bitwise-encoding.s`
Thumb-2 NEON logical-op test for `vand`, `veor`, `vorr`, `vbic`, `vorn`, `vmvn`, and the mask-based `vbsl`/`vbit`/`vbif`. The interesting dependencies are operand order and destination-as-mask behavior for the select/bit insert family, plus commented-out immediate forms intentionally not checked here. It anchors the basic NEON logical encoder and highlights a risk area where mnemonic families differ by only a few opcode bits.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-cmp-encoding.s`
Despite the filename, the visible content tests `vcvt` conversion encodings, not comparisons. It covers int/float conversions, fixed-point immediate forms (`#1`), and `d`/`q` register variants in Thumb mode. The mismatch itself is the main study note: treat this as a naming anomaly or copy/move artifact, and be careful when searching by filename alone.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-convert-encoding.s`
Thumb-2 conversion test like the prior file, but with `-mcpu=cortex-a9` and extra FP16 conversions `vcvt.f32.f16` / `vcvt.f16.f32`. Key coverage is int<->float, fixed-point immediate conversions, and half-precision support gating on target/cpu capabilities. Its integration role is stronger than the misnamed `cmp` file because it clearly extends the convert matrix into FP16 territory.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-dup-encoding.s`
Thumb-2 NEON duplication test for `vdup` from ARM core registers and from lanes of `d` registers into both `d` and `q` destinations. Important symbols are lane indices, element widths, and the two source classes (GPR vs vector lane). This is useful for studying register/lane field packing, with moderate risk because lane index bits are easy to mis-encode.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-minmax-encoding.s`
Thumb-2 test for `vmax` and `vmin` across signed, unsigned, and float forms for both `d` and `q` registers, plus 2-operand syntax aliases where destination doubles as first source. It exercises varied register numbers to expose encoding field placement. Integration-wise this locks down a large but regular compare/select family; the main study value is seeing how type bits and operand aliasing interact.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mov-encoding.s`
Large Thumb-2 NEON move test spanning immediate vector constants (`vmov.i*`, `vmvn.i*`), widen/narrow moves (`vmovl`, `vmovn`, `vqmovn`, `vqmovun`), and scalar lane moves between GPRs and vector lanes. It heavily covers immediate encoding patterns, signed/unsigned saturation variants, and lane load/store syntax. This is a high-value integration file because `vmov` is overloaded across many assembler forms; regression risk is correspondingly high.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mul-accum-encoding.s`
Thumb-2 multiply-accumulate family test for `vmla`/`vmls`, long forms `vmlal`/`vmlsl`, saturating doubling forms `vqdmlal`/`vqdmlsl`, and scalar-lane multiply operands. Important visible details are long destination widening, signed vs unsigned long ops, float vs integer MAC, and lane-indexed scalar source syntax. This file integrates multiple multiply pipelines and is useful for studying the scalar-lane encoding subcases that often regress separately.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mul-encoding.s`
Thumb-2 multiply family test for `vmul`, polynomial multiply `vmul.p8`, saturating high multiplies `vqdmulh`/`vqrdmulh`, long multiplies `vmull`, and doubling long multiplies `vqdmull`, including a lane form. It shows how element type, signedness, and result widening alter opcode families. The integration role is classic NEON arithmetic coverage; the lane form is the main high-risk corner.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-neg-encoding.s`
Thumb-2 unary negation test for `vneg.*` and saturating `vqneg.*` over `d` and `q` registers. Configuration is simple but still covers signed integer vs float negation and register width effects. Its value is as a compact sanity test for unary arithmetic encoding.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-pairwise-encoding.s`
Thumb-2 pairwise-operation test covering `vpadd`, pairwise long add `vpaddl`, pairwise accumulate long `vpadal`, pairwise min `vpmin`, and pairwise max `vpmax`. Important coverage includes mixed element sizes, signed/unsigned/f32 variants, and both `d` and `q` forms where applicable. This integrates reductions/permutations with arithmetic encoding and is a good study file for pairwise NEON instruction families.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-reciprocal-encoding.s`
Thumb-2 NEON reciprocal estimate/refinement test for `vrecpe`, `vrecps`, `vrsqrte`, and `vrsqrts`. It covers integer-estimate vs float-estimate forms and `d`/`q` variants. The file’s role is to pin the approximation/refinement opcodes, which are easy to confuse because the mnemonics differ only slightly.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-reverse-encoding.s`
Thumb-2 NEON byte/halfword reversal test for `vrev64`, `vrev32`, and `vrev16`. Important configuration is the reversal granularity suffix and destination width (`d`/`q`). Integration role is small but precise: it checks the vector shuffle/reverse encoder without involving multi-operand complexity.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-satshift-encoding.s`
Large Thumb-2 test for saturating shifts and narrowing rounds: register-controlled `vqshl`/`vqrshl`, immediate `vqshl`/`vqshlu`, and narrowing `vqshrn`/`vqshrun`/`vqrshrn`/`vqrshrun`. It spans signed/unsigned types, `d`/`q` widths, max legal immediates, and result narrowing from `q` to `d`. This is a dense encoder test where immediate interpretation and signedness are the key study risks.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shift-encoding.s`
Thumb-2 generalized shift test for register shifts `vshl`/`vrshl`, immediate shifts `vshl`/`vshr`/`vrshr`, widening shifts `vshll`, and narrowing shifts `vshrn`/`vrshrn`. Important symbols are signed vs unsigned right-shift semantics and max-width immediates (`#64`, etc.). Integration role is broad baseline coverage for NEON shift encodings and immediate range handling.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shiftaccum-encoding.s`
Thumb-2 test for shift-accumulate and insert families: `vsra`/`vrsra`, `vsli`, and `vsri`, including explicit 3-operand and assembler alias 2-operand forms. It heavily exercises immediate encoding, destination/source aliasing, and `d`/`q` width transitions. This is valuable integration coverage because alias syntax normalization is as important here as raw opcode emission.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shuffle-encoding.s`
Thumb-2 NEON shuffle/permutation test covering `vext`, `vtrn`, `vuzp`, and `vzip` on `d` and `q` registers. The crucial knobs are element-size suffixes and extraction immediates for `vext`. It serves as focused coverage for lane-reordering instructions that share a lot of parser structure but diverge in opcode fields.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-sub-encoding.s`
The visible content is identical in shape to the shuffle test (`vext`, `vtrn`, `vuzp`, `vzip`) and does not test subtraction. That makes the filename/content mismatch the primary risk: this may be an intentional duplicate, a placeholder, or a mistaken copy. Study note: do not assume semantic coverage from the filename here.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-table-encoding.s`
Thumb-2 table-lookup test for `vtbl.8` and table-extend `vtbx.8` with 1- through 4-register tables. It covers the brace-list syntax `{d16, d17, ...}` and the source index register varying independently of the table length. Integration-wise it validates one of the more specialized NEON syntaxes where list length directly changes encoding.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-vld-encoding.s`
Thumb-2 NEON load-structure test covering `vld1`-`vld4`, lane loads, aligned and unaligned forms, and writeback for strided register patterns. It mirrors the ARM-mode `vld` space but in Thumb encodings, with heavy dependence on alignment specifiers and alternating register lists like `{d16, d18, d20}`. Its role is broad parser/encoder coverage for complex structured loads; main risk is the interaction of alignment, list shape, and Thumb opcode layout.

## `sources/llvm-project/llvm/test/MC/ARM/neont2-vst-encoding.s`
Thumb-2 companion to the load test, covering `vst1`-`vst4`, lane stores, writeback, and one regression case tagged `rdar://11082188`. Important symbols are the same structured register-list forms and alignment qualifiers, but with store opcodes (`0x40/0xc0` leading bytes in checks). This integrates the Thumb structured-store encoder and highlights at least one historical bug around irregular register lists.

## `sources/llvm-project/llvm/test/MC/ARM/no-mve.s`
Negative capability test for MVE instructions under `thumbv8.1m.main-none-eabi`, with and without `+mve`. It distinguishes `mve.fp`-only ops (`vcadd.f32`, `vadd.f32`) from plain `mve` integer vector add (`vadd.i16`), showing that enabling `+mve` alone is insufficient for FP MVE. This is important integration coverage for feature gating and diagnostic precision, not encoding.

## `sources/llvm-project/llvm/test/MC/ARM/not-armv4.s`
Negative diagnostic test ensuring newer instructions are rejected for `armv4-unknown-unknown`. Key cases are `clz`, `rbit`, `movw`, and a large-immediate `mov`, with expected alternative notes such as `armv5t`, `armv6t2`, or `thumb2`. Its role is to keep architecture-requirement diagnostics stable and multi-cause error reporting informative.

## `sources/llvm-project/llvm/test/MC/ARM/obsolete-v8.s`
Negative ARMv8 test for deprecated/removed swap instructions `swp` and `swpb`. The only meaningful dependency is `-triple=armv8`, which must produce “armv7 or earlier” diagnostics. It protects ISA deprecation handling rather than encoding behavior.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-adr16-relocs.s`
Thumbv6-M object/relocation test for 16-bit `adr r0, _func2`, checking `R_ARM_THM_PC8` and the emitted addend via disassembly. The comments explain the subtle sign/addend handling for negative PC-relative offsets in Thumb16, which is the real study target. Integration role is relocation semantics for assembler-generated `adr` fixups, not just instruction bytes.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-adr32-relocs.s`
ARM/Thumb mixed relocation test for 32-bit `adr`, checking `R_ARM_ALU_PC_G0` in ARM mode and `R_ARM_THM_ALU_PREL_11_0` in Thumb. It also runs big-endian triples to ensure relocation/disassembly behavior is endian-stable. This file is central for PC-relative ALU relocation plumbing and addend reconstruction across instruction sets.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-arm-ldr-imm8-relocs.s`
ARM-mode relocation test for literal-form `ldrh`, `ldrsb`, `ldrsh`, and `ldrd` using imm8-style PC-relative encodings. Important configuration is `.arm` plus checks for repeated `R_ARM_LDRS_PC_G0` relocations and addends formatted either decimal or hex in objdump. It validates the less common signed/halfword literal relocation path, with risk concentrated in addend decoding.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-global.s`
Object test proving a same-file PC-relative computation to global `bar` is fully resolved, producing no relocations. The visible mechanism is `ldr r0, .LCPI` followed by `add r0, pc` and a constant `.long bar-(.LPC0_1+4)` whose value should already include Thumb-state oddness. Integration-wise this guards against unnecessary `R_ARM_REL32` emission.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldr-relocs.s`
Cross-mode relocation test for `ldr`/`ldrb` literal forms, with ARM using `R_ARM_LDR_PC_G0` and Thumb using `R_ARM_THM_PC12`. It also checks addend reconstruction for positive, zero, and negative adjusted references like `foo2-8` or `foo1+8`. This is core relocation coverage for the common literal-load path.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-diff-section.s`
Mixed positive/negative test for `ldrd` to symbols in another section: ARM should emit relocations, Thumb should reject with “unsupported relocation type” when `ERR` is defined. The visible purpose is to separate support between ARM `arm_pcrel_10_unscaled` and Thumb `t2_pcrel_10` handling across sections. Study note: section locality matters here; same syntax has different relocation feasibility by mode.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-same-section.s`
Same-section counterpart showing `ldrd` offsets can be fully resolved in ARM and Thumb with no relocations. Key symbols are `baz`, `label`, `foo`, and `bar`, arranged to exercise both forward and backward PC-relative offsets. It is useful for understanding when MC can fold `ldrd` literals locally instead of emitting fixups.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-thumb-ldr2-relocs.s`
Thumb-only relocation test for `ldrh`, `ldrsb`, and `ldrsh` literal loads, all expected to use `R_ARM_THM_PC12`. It checks several addend patterns (`foo1`, `foo1+8`, `foo2-8`) and validates objdump’s PC-relative display. This is the Thumb sibling of the ARM imm8 literal test, focused on the T2 literal encoding family.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-diff-section.s`
Negative test showing cross-section relocations for `vldr s0`, `vldr d0`, and `vldr.16 s0` are unsupported in ARM and Thumb for the targeted v8.2a FP16-capable triples. The important configuration is `.arch_extension fp16`, making `vldr.16` legal while still requiring relocation rejection. Integration role is to hold the line on unsupported VFP literal relocation types.

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-vldr-same-section.s`
Same-section VFP literal-load test for `vldr s0`, `vldr d0`, and `vldr.16 s0`, across ARM/Thumb and both endian variants, expecting no relocations. It demonstrates resolved positive and negative PC-relative offsets to `foo`, `bar-8`, `baz`, and `label-8`. This is the positive complement to the diff-section failure case and a good study file for VFP PC-bias differences between ARM and Thumb.

## `sources/llvm-project/llvm/test/MC/ARM/pkhbt-archs.s`
Architecture-availability test for `pkhbt` across several Thumb profiles. The comment explains the architectural matrix: valid from v6T2 upward except v7-M and apparently unavailable on current v8-M handling. Its integration role is feature gating and diagnostic stability for a single but historically awkward instruction.

## `sources/llvm-project/llvm/test/MC/ARM/pool.s`
Literal-pool emission test for `ldr r0, =0xba5eba11` followed by `.pool` in Thumb. Important symbols are autogenerated pool label `.Ltmp0` and the aligned `.long 3126770193` literal. This verifies pseudo-instruction lowering and pool placement rather than real instruction encoding complexity.

## `sources/llvm-project/llvm/test/MC/ARM/pr11877.s`
Very small assembler acceptance test for chained symbol assignments: `.long g`, `g = h`, `h = i`. The visible purpose is to ensure forward/self-referential symbol alias resolution does not crash or mis-evaluate. Integration role is parser/symbol-table robustness from a past bug report.

## `sources/llvm-project/llvm/test/MC/ARM/pr22395-2.s`
Regression test for parsing high `d16-d31` register lists under multiple `.fpu` settings when `-mattr +d16` is present on an old `armv4t-eabi` Thumb target. The key behavior is that `vldmia r0, {d16-d31}` should print expanded lists and not diagnose “register expected.” This guards parser/FPU-feature interaction around extended VFP register names.

## `sources/llvm-project/llvm/test/MC/ARM/pr22395.s`
Broader FPU gating regression on `armv4t-eabi`, checking that `.fpu neon`, `vfpv3`, `vfpv4`, `fp-armv8`, etc. enable `vldmia {d16-d31}` or `vadd.f32` without bogus VFP2 errors. The file’s structure is a matrix of `.fpu` directives followed by representative instructions. Its integration value is feature propagation from `.fpu` directives into register and instruction availability.

## `sources/llvm-project/llvm/test/MC/ARM/preserve-comments-arm.s`
Round-trip text-assembly test for `-preserve-comments -n`, comparing output against the source after normalizing `#Comment` to ARM-style `@Comment`. Important visible constructs are label-line comments, EOL comments, and `.ident ""`. This is a text streamer test, ensuring comments survive pretty-printing.

## `sources/llvm-project/llvm/test/MC/ARM/quad-relocation.s`
Negative object-emission test showing `.quad(symbol)` and `.8byte symbol` are unsupported relocation forms on ARM and ARM Darwin. The only important symbol is `symbol:` aligned to 8 bytes before those directives. It protects against accidental acceptance of 64-bit relocations in a 32-bit ARM object pipeline.

## `sources/llvm-project/llvm/test/MC/ARM/ra-auth-code-errors.s`
Negative unwind-directive test for the pseudo-register `ra_auth_code` inside `.save` and `push` register lists. It expects exact source-location diagnostics for illegal standalone/range uses and a duplicate-register warning in one mixed list case. Integration-wise this validates parser rules for pseudo-registers in exception/unwind metadata contexts.

## `sources/llvm-project/llvm/test/MC/ARM/ra-auth-code.s`
Positive unwind-data test for `.save {ra_auth_code}` combinations, emitted as `.ARM.exidx`/unwind opcodes visible through `llvm-readelf -u`. Important sequences are combinations with `r13` and `r11`, producing `pop ra_auth_code`, `pop {sp}`, and `pop {fp}` opcode orderings. This anchors how the assembler lowers the pseudo-register into unwind bytecode.

## `sources/llvm-project/llvm/test/MC/ARM/ras-extension.s`
Feature-gating test for the Reliability, Availability, Serviceability `esb` instruction. ARM and Thumb with `+ras` or thumbv8.1m.main should encode successfully, while `thumbv8m` without the feature should fail. Its role is compact but important feature plumbing coverage.

## `sources/llvm-project/llvm/test/MC/ARM/register-list-dup.s`
Diagnostic test for duplicate-register warnings and ordering/contiguity errors in register-list parsing, especially for `clrm` and `vscclrm`. It covers duplicates in explicit lists and ranges, plus more complex vector predicate register-list rules involving `vpr`, `q2`, and `d4/d5`. Integration role is parser-side register-list normalization and source-pointer accuracy.

## `sources/llvm-project/llvm/test/MC/ARM/register-token-source-loc.s`
Single diagnostic-location test for `add sp, r0, #4` on `armv6m`, ensuring each alternative parse failure points at the correct token. It specifically checks caret placement for the overall instruction, the first register constraint, the `sp` requirement, and excess operands. This is about UX correctness in diagnostics rather than ISA semantics.

## `sources/llvm-project/llvm/test/MC/ARM/reloc-directive-err.s`
Negative `.reloc` directive test for an unknown relocation name `R_INVALID`. It also checks the textual printer path keeps the bad relocation name intact before object emission rejects it. Integration role: `.reloc` parsing/printing/validation pipeline.

## `sources/llvm-project/llvm/test/MC/ARM/reloc-directive.s`
Positive `.reloc` directive test across little- and big-endian ARMv7 Linux. It covers symbolic and numeric addends, ELF relocation-name aliases (`BFD_RELOC_*`), and verifies that ARM `Elf32_Rel` stores no explicit addend in `.data`. This is a concentrated study file for manual relocation injection behavior.

## `sources/llvm-project/llvm/test/MC/ARM/relocated-mapping.s`
Implementation-detail test ensuring relocated data emitted with `.word somewhere` still causes `$d` mapping symbols between `$a` code regions. The key sequence is `add`, `.word`, `add`, with symbol table checks for `$a`, `$d`, `$a`. Integration role is MC streamer mapping-symbol correctness even when emission bypasses raw-byte APIs.

## `sources/llvm-project/llvm/test/MC/ARM/seh-checks.s`
Negative Windows ARM SEH validation for mismatched prologue/epilogue directive lengths. `func2` and `func3` intentionally mismatch actual instruction byte counts vs `.seh_*` descriptions, while `func1` is exempt because alignment makes epilogue length indeterminate. This file integrates instruction-size accounting with unwind directive validation.

## `sources/llvm-project/llvm/test/MC/ARM/seh-checks2.s`
Negative SEH state-machine test for missing `.seh_startepilogue`, missing `.seh_endprologue`, and unterminated epilogues. Each function is constructed to trigger a specific control-flow error in unwind annotation sequencing. It is useful for understanding the assembler’s internal SEH prologue/epilogue state tracking.

## `sources/llvm-project/llvm/test/MC/ARM/seh-epilog-packing.s`
Positive SEH test for when epilogues can be packed and/or share prologue opcode suffixes. Functions `func1`-`func3` and `notshared1`/`notpacked2`/`notpacked3` differentiate shared, packed, non-shared, and non-packed cases through instruction ordering, tailcalls, conditionality, and location in function. This is a high-value integration test for Windows unwind compression heuristics.

## `sources/llvm-project/llvm/test/MC/ARM/seh-epilog-sharing.s`
SEH test focused on multiple epilogues and opcode sharing across scopes. `func1` demonstrates reuse of identical epilogue opcode sequences even with different conditions; `func2` demonstrates sharing with prologue tails and partial reuse across distinct epilogues. Study note: this file models the deduplication/indexing behavior in xdata rather than simple packed/unpacked classification.

## `sources/llvm-project/llvm/test/MC/ARM/seh-packed.s`
Large positive/negative matrix for fully packed Windows unwind encodings. It covers many prologue/epilogue shapes: plain pushes, frame chaining via `r11`, homed parameters, folded stack adjustments, VFP save ranges, fragments, and several intentionally non-packable patterns. This is one of the densest SEH integration tests; the main risk is that small codegen or matcher changes can alter packability and xdata layout.

## `sources/llvm-project/llvm/test/MC/ARM/seh.s`
Comprehensive end-to-end SEH emission test checking section layout, relocations into `.xdata`/`.pdata`, unwind opcodes, handlers, fragments, and conditional epilogues. Important symbols are `func`, `func2`, `func3`, `fragment`, `condepilog`, plus `smallFunc`/`handlerFunc` as no-op/no-unwind corner cases. This is the anchor file for Windows ARM unwind metadata generation across assembler text and object round-tripping.

## `sources/llvm-project/llvm/test/MC/ARM/simple-fp-encoding.s`
Extensive ARM-mode VFP/NEON floating-point encoding test under Cortex-A8 Darwin. It spans arithmetic, compares, conversions, register transfers (`vmov`, `vmrs`, `vmsr`), loads/stores, block transfers, fixed-point conversions, conditional forms, and immediate constant encodings in both VFP and NEON aliases. This file is effectively a broad regression suite for classic ARM VFP syntax and is valuable as a study catalogue of scalar FP encodings.

## `sources/llvm-project/llvm/test/MC/ARM/single-precision-fp.s`
Negative capability test for a single-precision-only Thumbv8 configuration with `-fp64 -fpregs64 -neon`. It ensures double-precision operations, 64-bit register moves, many `.f64` conversions/selects/rounding ops, and oversized `d` register lists are rejected, while certain `d` register load/store/move forms remain allowed. Integration-wise it verifies nuanced feature gating: “no double precision arithmetic” is not the same as “no `d` register syntax at all.”

## `sources/llvm-project/llvm/test/MC/ARM/speculation-barriers-errors.s`
Negative predication test for speculation-barrier instructions under ARM and Thumb. It proves `csdb`, `ssbb`, `pssbb`, and even `hint`/`dsb` aliases to those barriers must not be conditional or placed under IT-style condition codes. This locks down a subtle parser/semantic rule: these are non-predicable barriers.

## `sources/llvm-project/llvm/test/MC/ARM/speculation-barriers.s`
Positive/negative feature test for `csdb`, `ssbb`, and `pssbb` in ARMv8-A ARM/Thumb and failure on Thumbv6-M. Important configuration is the architectural baseline rather than specific CPUs. Integration role is simple but current: encoding plus minimum-ISA diagnostics for speculative-execution barriers.

## `sources/llvm-project/llvm/test/MC/ARM/sub-expr-imm.s`
Object/disassembly test showing immediate arithmetic with label differences is folded consistently whether written symbolically or numerically. The core example is `sub r10,r3,#(AES_encrypt-AES_Te)` matching `#(6*11*4)`, and corresponding `.word` constants matching. This protects expression evaluation consistency between code and data emission.

## `sources/llvm-project/llvm/test/MC/ARM/subtarget-nop.s`
Object/disassembly test that `nop` and alignment padding depend on selected `.arch`. `armv6` and `armv4t` use `mov r0, r0`, while `armv7-a` uses architectural `nop`, including for padding inserted by `.p2align`. Integration role is subtarget-sensitive pseudo-instruction lowering.

## `sources/llvm-project/llvm/test/MC/ARM/symbol-variants-errors.s`
Negative parser test for symbol variant syntax like `bar(got)`/`bar(plt)`. It covers an invalid variant name, a missing closing parenthesis, and illegal expression content inside the variant. This is pure expression-parser/diagnostic coverage.

## `sources/llvm-project/llvm/test/MC/ARM/symbol-variants.s`
Large relocation-variant test for ARM and Thumb object emission. It covers empty/default, `NONE`, `PLT`, `GOT`, `GOTOFF`, several TLS forms (`TPOFF`, `TLSGD`, `TLSLDO`, `TLSCALL`, `TLSDESC`, `TLSLDM`), `TARGET1/2`, `PREL31`, relative expressions, `_GLOBAL_OFFSET_TABLE_`, and `GOT_PREL`. This is a key integration file for ARM target-expression lowering and symbol-table TLS typing.

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error1.s`
Negative Thumb2 modified-immediate test. It checks that an unencodable symbolic immediate in `add r1, r2, sym0` yields “out of range immediate fixup value,” and that `mov r0, .L2` produces an unsupported relocation error instead of taking the wrong path. This guards fixup selection and range validation around modified-immediate instructions.

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error2.s`
Negative parser/selector test ensuring `mov` with `:upper16:` or `:lower16:` does not accidentally match the Thumb modified-immediate `mov` form. The expected diagnostics enumerate ARM-mode-only alternatives and immediate-range notes. Its role is to prevent ambiguous operand parsing between MOVW/MOVT-style expressions and modified immediates.

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup.s`
Positive Thumb2 modified-immediate test covering arithmetic/logical instructions and `mov` with constants that use ARM’s rotated/replicated immediate encoding space. It also checks a local label difference `.L2 - .L1` folding to `#4`. This is the main correctness file for symbolic constant evaluation into Thumb2 modified-immediate encodings.

## `sources/llvm-project/llvm/test/MC/ARM/tMOVSr.s`
Assertion-enabled Thumbv8 test ensuring `movs r2, r3` selects the narrow 16-bit encoding. The entire purpose is encoded in the comment and single `CHECK` line. Integration role is instruction selection preference, not just legality.

## `sources/llvm-project/llvm/test/MC/ARM/target-expressions.s`
ARM-mode target-expression test for `:lower16:` / `:upper16:` and GNU `#:` variants with symbols, absolute constants, and parenthesized expressions. It also checks relocation emission for symbol-bearing cases (`R_ARM_MOVW_ABS_NC`, `R_ARM_MOVT_ABS`) while constant cases print normalized numeric expressions. This file is the main reference for MOVW/MOVT operand-expression syntax support.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-8-bit-relocs.s`
Thumb literal/ALU relocation test for split 8-bit symbol fragments `:upper8_15:`, `:upper0_7:`, `:lower8_15:`, and `:lower0_7:`. It verifies textual preservation and relocation kinds `R_ARM_THM_ALU_ABS_G3/G2_NC/G1_NC/G0_NC`. Integration role is narrow but foundational for Thumb multi-fragment constant materialization.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-add-sub-width.s`
Thumb instruction-width selection test for `add`/`adds`/`sub`/`subs` under v6-M and v7-M, including conditional forms inside an IT block. It demonstrates which forms choose 16-bit encodings vs widened `.w` encodings and how two-operand syntax biases the preferred encoding. This is a useful study file for the assembler’s width-selection heuristics.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-branch-errors.s`
Negative branch-diagnostic test for misaligned or otherwise invalid Thumb branch immediates: `b`, `bl`, `cbnz`, `beq`, and immediate `blx`. It emphasizes the ARM/Thumb target-alignment rules and proper operand-class diagnostics for `blx #2`. Integration role is branch-range/alignment validation and multi-alternative error reporting.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-cb-offsets.s`
Negative fixup-range test for `cbz`/`cbnz` under Thumbv7-M and Thumbv8-M.base. The layout deliberately places labels before/after wide gaps or misaligned boundaries to trigger “out of range pc-relative fixup value,” with one near-limit success case guarded by `CHECK-NOT`. This protects the special small-range branch fixup logic.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-cb-thumbfunc.s`
Object/disassembly test showing `cbnz r0, label4` targets a `.thumb_func` symbol correctly, producing `imm = #0` to address `0x4 <label4>`. The interesting dependency is symbol Thumb-state metadata rather than encoding shape. It is a tiny but targeted control-flow-symbol test.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-diagnostics.s`
Large negative-diagnostics suite for Thumb assembly parsing across several architecture levels. It covers operand class/range errors, register-list restrictions, branch ranges, IT-block rules, feature-gated instructions, load/store writeback hazards, bitfield widths, and many nuanced architecture-profile differences. This is a major UX/regression file for assembler diagnostics and a good study source for Thumb legality rules.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-far-jump.s`
Object relocation test around far Thumb calls. The first `bl end` is close enough to resolve locally even across `.space 8192`, while `bl main2` in another function must retain `R_ARM_THM_CALL`. Integration role is branch relaxation and relocation retention for inter-function calls.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-fixups.s`
Thumbv6-M `--show-encoding` test for split-constant fixup kinds on `_foo`, including GNU `#:` spelling variants. The important outputs are the fixup kinds `fixup_arm_thumb_upper_*` / `lower_*` attached to `movs`/`adds`. This is the low-level mirror of the object relocation test for Thumb 8-bit fragment expressions.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-fp-armv8.s`
Thumb FP Armv8 feature test covering FP16 bottom/top conversions (`vcvtb`/`vcvtt`), new rounding conversions (`vcvta/n/p/m`), `vsel*`, `vmaxnm`/`vminnm`, and `vrint*`. It uses conditional execution in IT blocks for some forms, so it also incidentally checks predicable encoding of these newer FP ops. Integration-wise this is a targeted Armv8 FP extension encoder suite.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-function-address.s`
Symbol-table test for Thumb-state bit propagation into function symbol values, including a `%gnu_indirect_function`. Important symbols are `func_label`, `foo_impl`, `foo_resolver`, `foo`, and `label`, with checks that bit 0 is set for Thumb functions but not for the later ARM-typed `label`. This protects function-address semantics and `.type` interaction with symbol state.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-hints.s`
Thumb hint/barrier test across several targets and CPUs. It checks encodings for `nop`, `yield`, `wfe`, `wfi`, `sev`, plus `dmb/dsb/isb`, and also validates older/pre-UAL fallback plus diagnostics when features are missing. This integrates pseudo-hint lowering, barrier syntax defaults (`sy`), and feature gating.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-hvc-virt-diagnostics.s`
Virtualization-extension gating test for `hvc #0` and `hvc.w #0` in Thumb. With `+virtualization` they encode identically as wide forms; without it, diagnostics must mention `virtualization-extensions`. The file is a compact feature-check regression.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-ldr-stretch.s`
Layout/relaxation regression test ensuring growth of upstream branches does not spuriously widen later literal `ldr.n` instructions. The constructed function `fn` relies on `.p2align 2` to absorb stretch so three `ldr` literals remain narrow and a later `cbz` stays in range. This is a subtle assembler-layout integration test, not a simple encoding check.

## `sources/llvm-project/llvm/test/MC/ARM/thumb-load-store-multiple.s`
Negative and profile-dependent positive test for Thumb load/store-multiple and push/pop register-list legality. It checks SP/PC/LR restrictions, IT-block placement rules for instructions touching `pc`, and a few valid `v7a` behaviors such as `pop {sp}` lowering to `ldr sp, [sp], #4`. Its role is enforcing architectural register-list semantics and instruction-placement rules.


