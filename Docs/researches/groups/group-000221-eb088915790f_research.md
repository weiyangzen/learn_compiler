## `sources/binutils-gdb/gas/testsuite/gas/arm/pr29494.s`
Compiler-emitted Cortex-M0 Thumb assembly for `mp_obj_int_binary_op`, plus `.cfi_*`, `.loc`, `.debug_*`, EABI attributes, rodata strings `.LC5/.LC8`, and many hidden externs such as `mpz_*`, `mpn_*`, `mp_raise_*`, `mp_obj_*`, and `__aeabi_fdiv`. Its role is a GAS regression stress fixture for large Thumb functions with dense debug metadata, long branches, section switching, and unwind info; the main risk area is assembler handling of DWARF/range/location lists and relaxation rather than the underlying arithmetic logic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/pr9722.s`
Minimal mode-switch test that starts in Thumb, enables unified syntax after a `nop`, then upgrades `.arch` from `armv4t` to `armv6t2` before another `nop`. It checks that GAS tracks architecture/syntax transitions correctly across already-emitted instructions; study note: the interesting state is directive order, not instruction content.

## `sources/binutils-gdb/gas/testsuite/gas/arm/predres.s`
Tiny UAL fixture for prediction-restriction mnemonics `cfprctx`, `dvprctx`, and `cpprctx` in `.text`. It depends only on unified syntax and validates mnemonic acceptance/encoding for this instruction family; risk is parser drift for rarely used system instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/push-pop.s`
Straight-line `push`/`pop` coverage over singleton, multi-register, and high-register (`r9`) register lists. It exists to verify register-list parsing and encoding symmetry for stack aliases; main risk is accidental acceptance/rejection changes for high-register forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/r15-bad.s`
Negative test enumerating many instructions that illegally use `r15`/`pc` in destination, source, accumulator, or address positions (`mul`, `mla`, `sml*`, `qadd*`, `clz`, `umaal`, `strex`, `ssat*`, `rev`, `ldrex`, `swp`, etc.). Its integration role is diagnostic validation for PC-forbidden operand rules; study it as a matrix of operand-position checks and watch for assembler over-permissiveness.

## `sources/binutils-gdb/gas/testsuite/gas/arm/reg-alias.s`
Uses `.req` to create case-sensitive aliases `MMUPurgeTLBReg` and `MMUCP`, then emits `MCR` using those aliases. The file validates alias lookup, coprocessor/register alias substitution, and preservation of case sensitivity; the padding `nop`s keep object-format differences from obscuring the test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/relax_branch_align.s`
Thumb branch-relaxation case with local labels, `beq`/`bne`, an `.align 2`, and a `.rept` block sized to pressure displacement ranges. It checks that branch-size/offset decisions stay correct when alignment and filler data move targets; risk is off-by-alignment relaxation bugs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/relax_load_align.s`
Two Thumb `ldr` literals separated from the pool label by `.align 2`, preceded by a large `adds` immediate. The comment states the historical failure: relaxation did not compensate for alignment and could prematurely widen the second load; this is therefore a targeted literal-load relaxation regression.

## `sources/binutils-gdb/gas/testsuite/gas/arm/reloc-bad.s`
Negative relocation syntax test: `ldr r0, 0` in Thumb and ARM mode without a valid literal/addressing form. Its role is to ensure GAS rejects raw absolute `0` operands in contexts that require a proper expression or bracketed form.

## `sources/binutils-gdb/gas/testsuite/gas/arm/reloc-fdpic.s`
Exercises FDPIC-specific relocations with `.word myfunc(GOTFUNCDESC)`, `(...GOTOFFFUNCDESC)`, and `(...FUNCDESC)`, then defines `myfunc`. This is pure relocation-syntax coverage for function descriptor ABIs; risk is relocation parser/assembler emission mismatch rather than code generation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/req.s`
Comprehensive `.req`/`.unreq` alias lifecycle test: builtin alias use, alias creation/removal, attempted removal of builtin `r0`, case behavior (`foo`, `FOO`, `Foo`), and re-aliasing after deletion. It validates symbol-table cleanup and case-folding edge cases; study note: the comments document a historical stale-uppercase-alias bug.

## `sources/binutils-gdb/gas/testsuite/gas/arm/sb.s`
Single-instruction fixture for `sb` under unified syntax. Its purpose is simple mnemonic acceptance/encoding coverage for this barrier/system instruction.

## `sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad-pc.s`
Macro-generated negative matrix for data-processing and test instructions that use `pc` either as operand or as shift register (`lsr pc`). It depends on `.irp` macros to scale coverage and verifies that GAS rejects illegal PC-in-shifted-register combinations consistently across instruction families.

## `sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad.s`
Negative shift-syntax coverage for nested shifts such as `asr r0, r1, r2, ror #5` and invalid Thumb/unified combinations involving `ror`/`lsl` with extra shift suffixes. The file checks operand grammar and encoding selection across pre-UAL and UAL parsing paths.

## `sources/binutils-gdb/gas/testsuite/gas/arm/simd_by_scalar_low_regbank.s`
Macro-driven NEON-by-scalar coverage for `vmul`, `vmla`, and `vmls` using `d` and `q` destinations with scalar lane references like `dN[idx]`. The comments capture the real constraints under test: scalar source register bank restrictions and lane-index range limits; risk is incorrect operand validation for low-register-bank rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/smc-bad.s`
Negative `smc` immediate-range and mode/CPU coverage across ARM, Thumb, and unified syntax with `cortex-a8`. It tests that GAS enforces encoding-size limits and architecture availability for secure monitor calls.

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-usage-t.s`
Large positive Thumb-2 fixture enumerating legal `sp`/`pc` uses in moves, arithmetic, loads/stores, address-generation, and stack adjustments under `.arch armv7-r`. It acts as the “allowed forms” companion to bad-validation tests; study it as a whitelist of special-case register rules from the architecture manual.

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-validations-bad-t.s`
Very broad negative Thumb-mode operand-validation matrix, with macros for IT-block-conditioned loads plus hundreds of bad/unpredictable `sp`/`pc` combinations across `ldr*`, `str*`, `ldrex*`, `strex*`, `ldrd/strd`, and related forms. Its role is diagnostic enforcement for Thumb-specific special-register rules, including rewrites to hints like `PLD`/`PLI`; risk is regressions in parser-side classification of bad vs unpredictable vs alternative mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-validations-bad.s`
ARM-mode counterpart to the Thumb negative validation file, focusing on illegal/unpredictable `pc`/`sp` usage in loads, stores, exclusive accesses, doubleword transfers, and writeback forms. It ensures ARM-state operand rules remain distinct from Thumb rules and that diagnostics match architecture constraints.

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-usage-thumb2-relax.s`
Thumb-2 relaxation/validation test that uses `sp` in `add.w`, `sub.w`, `addw`, `subw`, logical ops, and `smla*` macros. It checks that instruction selection/relaxation does not “helpfully” turn invalid `sp` uses into something else.

## `sources/binutils-gdb/gas/testsuite/gas/arm/srs-arm.s`
ARMv6 coverage for the `srs*` family with multiple addressing aliases (`db/ia/da/ib`, `ea/fd/fa/ed`), writeback variants, and both valid `r13` and suspicious `r4` bases. It validates alias decoding and operand restrictions for Store Return State instructions in ARM state.

## `sources/binutils-gdb/gas/testsuite/gas/arm/srs-t2.s`
Thumb-2/ARMv6T2 version of the `srs` coverage with a reduced alias set. It serves the same integration role as `srs-arm.s` but for Thumb encodings and availability rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/stm-ldm.s`
Basic ARM/UAL coverage for `stmfd sp!` and `ldmia sp!` using every single register, multi-register lists, and aliases like `sl/fp/ip`. It validates register-list parsing, stack-mode aliases, and single-register canonicalization.

## `sources/binutils-gdb/gas/testsuite/gas/arm/strex-bad-t.s`
Negative Thumb test for `strexh` and `strexb`, covering illegal immediates, writeback, register offsets, same-register hazards, negative offsets, and forbidden `sp`/`pc` destinations or operands. The file targets strict address-mode and register-class validation for exclusive stores.

## `sources/binutils-gdb/gas/testsuite/gas/arm/strex-t.s`
Positive Thumb coverage for legal `strexh`/`strexb` forms with `[r2]`, explicit zero offset, and `[r13]`. It complements the bad file by documenting the accepted addressing subset.

## `sources/binutils-gdb/gas/testsuite/gas/arm/svc.s`
Covers `swi` and `svc` synonyms in ARM and Thumb, with architecture pinned to `armv4t` and mode switches between `foo` and `bar`. This checks mnemonic aliasing and immediate-width differences between ARM and Thumb encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/t16-bad.s`
Large negative Thumb-1 file built with macros to enumerate operations that ARM allows but 16-bit Thumb does not: high registers, shifted operands, unsupported immediates, invalid ldst forms, bad LDM/STM/PUSH/POP lists, conditional suffixes, and multiply corner cases. It is an encoding-selection/diagnostic stress test for the narrow Thumb ISA.

## `sources/binutils-gdb/gas/testsuite/gas/arm/t2-branch-global.s`
Single Thumb-2 branch to an absolute constant (`b 0x10`) under `.arch armv7`. The comment is the key: GAS must not relax/rewrite this as if it were a symbolic branch target.

## `sources/binutils-gdb/gas/testsuite/gas/arm/target-reloc-1.s`
Three `.word` expressions using `foo(TARGET2)` with addends placed before, after, and around the relocation syntax. It is pure parser/relocation-expression coverage for TARGET2 reloc handling.

## `sources/binutils-gdb/gas/testsuite/gas/arm/tcompat.s`
ARM-side source-compatibility test for Thumb-style mnemonics and operand counts: `cpy`, Thumb-like shift aliases, `neg`, `push/pop`, two-operand arithmetic, and `rrx`. It validates that GAS accepts compatibility spellings in ARM mode without confusing them with Thumb encoding rules.

## `sources/binutils-gdb/gas/testsuite/gas/arm/tcompat2.s`
Thumb function exercising three-operand forms of traditionally Thumb two-operand arithmetic (`adc`, `and`, `eor`, `mul`, `orr`, `bic`, `sbc`). It checks that GAS selects legal encodings for commutative/non-commutative cases and preserves a.out-friendly padding.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-b-bad.s`
Negative/extreme-range Thumb branch test with carefully chosen backward/forward displacements and a large `.space` gap between labels `f` and `g`. The comments describe historic sign/forward-backward misassembly bugs, so this file specifically guards branch-offset direction and range calculations.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-nop.s`
Minimal aligned Thumb file containing only `nop`. Its value is mostly encoding/disassembly sanity in a clean 16-bit Thumb context.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-w-bad.s`
Negative test for `.w` suffix acceptance under `.arch armv4t`: `mov.w` and `mrs.w` should not be valid there. It targets architecture gating of wide Thumb encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb-w-good.s`
Positive counterpart showing legal `.w` usage across changing architectures: `bl.w` on `armv4t`, `mrs.w` on `armv6-m`, and wide `push/pop` on `armv6t2`. It checks that `.w` validity depends on both mnemonic and current architecture.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb.s`
Large mixed ARM/Thumb corpus covering classic Thumb-1 ALU, shifts, branches, loads/stores, stack ops, PC/SP-relative forms, mode switches, `adr`, literal loads, long-offset branches, and symbol handling. It is a broad end-to-end assembly/disassembly fixture; study notes should focus on encoding diversity, local/global branch resolution, and interworking boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb1_unified.s`
Small unified-syntax Thumb-1 sample for common `movs/adds/subs/cmp`, `adr`, `ldr`, stack adjustment, and `rsbs` forms under `armv4t`. It validates that UAL spelling still maps onto Thumb-1 encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_add.s`
Thumb-2 positive coverage for `add/sub` with `pc`, `sp`, high registers, large immediates, and `rsbs`. The file exists to drive correct choice among 16-bit, 32-bit, `addw/subw`, and special SP/PC forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_bad_reg.s`
Massive negative Thumb-2 operand-validation matrix for special-register misuse (`r13`/`sp`, `r15`/`pc`) across arithmetic, bitfield ops, branches, system ops, multiply/long-multiply, saturating ops, pack/unpack, table branches, and many DSP instructions. Its integration role is to keep special-register rules enforced consistently across the full Thumb-2 opcode surface.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_bcond.s`
Thumb-2 IT-block test containing conditional branch/call/exchange/table/system/load forms (`bne`, `bcc.w`, `blcs`, `blxlt`, `bxeq`, `tbbgt`, `svclt`, `ldreq pc`). It checks which instructions are permitted and how conditionals interact with IT state and wide encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_invert.s`
Immediate-encoding test for Thumb-2 logical/arithmetic operations with constants like `0xffc00000` and `0x7fffffff`, plus `mov`/`mvn`. It targets the assembler’s constant canonicalization/inversion logic for modified-immediate encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it.s`
Positive IT-block coverage with many ALU/shift/move/compare forms, including high registers and `.n` width selection. It verifies which instructions may appear inside IT blocks and when GAS must choose narrow vs wide encodings without breaking IT legality.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_bad.s`
Negative IT-block validation for forbidden instructions inside IT (`b`, `bl`, `blx`, `cbz`, `bx`, `tbb`, `cps`, `bkpt`, `setend`, nested `it`, barrier-like ops). Its role is to ensure IT restrictions are enforced at parse/encode time.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_it_search.s`
Contains `nop.w`, a raw `.long 0xbf080000`, and another `nop.w` in Thumb mode. This is a search/recognition fixture for IT encodings embedded as data, guarding against false interpretation during scanning/relaxation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldmstm.s`
Positive Thumb-2 `ldm/stm` coverage across `ldmia/ldmdb/stmia/stmdb`, high registers, `sp`, conditionals, and GAS rewrites of single-register cases into `ldr/str`. It documents both architecturally valid encodings and assembler canonicalizations, which is the main integration point.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldmstm_bad.s`
Negative Thumb-2 `ldm/stm` file for UNPREDICTABLE cases: `pc` base, writeback with base in list, forbidden register sets, and problematic wide encodings. It complements the good file by locking down diagnostics and non-acceptance of unsafe forms.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6.s`
Literal-constant materialization test on Thumb ARMv6 using repeated `ldr =imm` pseudo-ops for several constants, then `.pool`. It checks how GAS expands constants on an architecture without the richer ARMv6T2 immediate-move options.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6t2.s`
Same pseudo-literal coverage on ARMv6T2, now including high registers `r8` and `r9`. It verifies that GAS upgrades to better encodings when the architecture allows them and still emits/load-pools correctly for high registers.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_highregs_armv6t2.s`
Focused constant-materialization rules test: some `ldr =imm` cases must become `mov.w`, some `movw`, and `sp/pc` cases must remain literal loads because immediate moves would be unpredictable. The comments are the study guide; risk is assembler choosing a semantically wrong optimization.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldstd_unpredictable.s`
Thumb-2 negative/unpredictable coverage for `strd`/`ldrd` with writeback where base overlaps transferred registers. It is tied to Cortex-A9 and guards correct diagnostic classification of architecturally unpredictable doubleword transfers.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_mul-bad.s`
Negative IT/multiply test showing illegal narrow conditional `mul`, illegal conditional `muls`, nonexistent 32-bit `muls`, and high-register misuse. It ensures GAS does not silently choose encodings that Thumb-2 does not actually provide.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_mul.s`
Positive counterpart covering when `mul` can use 16-bit encoding, when high registers force 32-bit encoding, when operand mismatch forces 32-bit encoding, and when explicit `.w` does so. Its role is encoding-selection regression coverage.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_pool.s`
Thumb literal-pool test for integer constants and external symbols, mixing plain `ldr`, `ldr.n`, `ldr.w`, high registers, macros, and explicit `.pool` placement. It checks pool entry reuse, width-specific pseudo-op expansion, and symbol literal support.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_relax.s`
Macro-heavy Thumb-2 relaxation corpus spanning literal loads, sign/zero-extending loads, register-offset forms, post/pre-indexing, `adr/adr.w`, alignment conflicts, and backward/forward local labels. It is a central assembler relaxation fixture; the main risk is wrong size/offset decisions when multiple relaxable instructions and alignments interact.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_str-bad.s`
Negative Thumb-2 store test rejecting `str` to `pc`-relative destinations and `str pc, [r0]`. It validates that GAS does not treat store operands like load literals.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_vpool.s`
Extensive Thumb+NEON literal-pool coverage for `vldr` of `s` and `d` registers from many constants, with alignment-sensitive pools, padding reuse, entry sharing, and mixed 4-byte/8-byte pool entries. This is a pool-allocation and constant-dedup stress test; study notes should focus on pool alignment, slot reuse, and value aliasing rules documented in the comments.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb32.s`
Very broad Thumb/Thumb-2 encoding corpus: modified immediates, add/sub variants, ALU families via macros, branches short/wide, CPS/IT/hints, loads/stores, exclusives, LDM/STM, multiply/DSP ops, saturating ops, pack/unpack, system instructions, SRS, and more. It functions as a general opcode/encoding smoke suite; risks cluster around width selection, aliasing, condition handling, and special-register constraints.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbrel.s`
Small relocation fixture ensuring PC-relative differences against a local Thumb function symbol (`b - a`) are emitted correctly. The important symbol is `b` being explicitly typed `%function`, which affects Thumb-ness and relocation semantics.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbv6.s`
Thumbv6 feature-acceptance test for `cps*`, `cpy`, `rev*`, `setend`, and sign/zero-extension instructions. It mainly verifies architecture gating for new Thumbv6 instructions, with padding included for object-format stability.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbv6k.s`
Thumbv6K fixture covering low-power/event hints `yield`, `wfe`, `wfi`, and `sev`. Its purpose is straightforward mnemonic/encoding acceptance under the right architecture.

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumbver.s`
Checks that a `.symver`-exported alias of a Thumb function remains marked as Thumb by combining `.thumb_set`, `.symver`, `%function`, and `.thumb_func`. The integration concern is symbol metadata, not instruction behavior.

## `sources/binutils-gdb/gas/testsuite/gas/arm/tls.s`
ARM and Thumb TLS relocation suite covering `.tlsdescseq`, `tlscall`, `tlsgd`, `tlsldm`, `gottpoff`, `tpoff`, and `tlsdesc`, plus a PR 18481 section testing `tpoff` arithmetic around `tbase` in `.tdata`. This is assembler+relocation coverage for TLS ABIs and interworking, with pool expressions carefully anchored to local labels.

## `sources/binutils-gdb/gas/testsuite/gas/arm/ual-vcmp.s`
Unified-syntax positive coverage for `vcmp`/`vcmpe` with `f32` and `f64` zero immediates written in many lexical forms (`0`, `0.0`, scientific, hex zero). It checks parser normalization of zero-only floating immediates.

## `sources/binutils-gdb/gas/testsuite/gas/arm/udf-bad.s`
Negative undefined-instruction test for out-of-range immediates in ARM `udf`, Thumb `udf`, wide Thumb `udf.w`, and narrow `udf.n`. It validates immediate-width enforcement across the three encodings.

## `sources/binutils-gdb/gas/testsuite/gas/arm/udf.s`
Positive `udf` coverage for default/immediate forms in ARM and Thumb, including `.n`, `.w`, and use inside IT blocks. It checks that GAS picks the right narrow/wide undefined-instruction encoding and allows conditional Thumb cases where legal.

## `sources/binutils-gdb/gas/testsuite/gas/arm/undefined-insn.s`
A single raw `.inst 0xffffffff` fixture. Its purpose is to verify that GAS can emit an explicitly specified undefined instruction word without reinterpretation.

## `sources/binutils-gdb/gas/testsuite/gas/arm/undefined.s`
Minimal undefined-symbol/literal reference test using `ldr a1, .Lval` where `.Lval` is not provided in the snippet. It exists to exercise assembler handling of unresolved local-style literal references.

## `sources/binutils-gdb/gas/testsuite/gas/arm/undefined_coff.s`
COFF-flavored counterpart using `ldr a1, Lval` without the leading dot. The distinction matters because symbol naming/undefined handling differs across object formats.

## `sources/binutils-gdb/gas/testsuite/gas/arm/unpredictable.s`
Raw-word corpus of architecturally unpredictable encodings, each annotated with its decoded instruction (`ldm*`, `ldr*`, `mla`, `mrs`, `mul`, `smull/umull`, `swp`, etc.), ending with a `nop` marker. It bypasses the parser and targets disassembly/diagnostic treatment of already-encoded unpredictable instructions.

## `sources/binutils-gdb/gas/testsuite/gas/arm/unwind-pacbti-m.s`
ARMv8.1-M Mainline unwind test with PACBTI extensions enabled via `.arch_extension pacbti` and EABI attributes, using `.fnstart/.fnend` and `.save` including `{ra_auth_code}`. It validates unwind annotation support for return-address authentication saves/restores in Thumb mode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/unwind.s`
Compact EHABI/unwind annotation corpus using `.fnstart`, `.save`, `.movsp`, `.pad`, `.setfp`, `.personality`, and `.handlerdata` across ARM and Thumb functions, including iwMMXt register saves. Its integration role is unwind-table generation rather than executable semantics; risks are directive-to-unwind mapping bugs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/v4bx.s`
Single `bx lr` under `.arch armv4`. This is a narrow architecture-gating test for `bx` availability/encoding on pre-v5-era settings as handled by GAS.

## `sources/binutils-gdb/gas/testsuite/gas/arm/v8_1m-mve.s`
Mixed MVE/VFP fixture using `vstmia/vldmia`, `vpush/vpop`, `vpst`, `vstrwt.u32`, FPSCR store syntax, scalar `vstr/vldr`, and wide `s`/`d` register lists. It tests acceptance of ARMv8.1-M/MVE syntax, including cases the comment says historically triggered false errors for `vpush/vpop {s0-s31}`.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vcmp-noprefix-imm.s`
Thumb FPv5 test for `vcmp.f32 s0, 0.0` without the `#` immediate prefix. Its purpose is parser permissiveness/UAL normalization for zero FP immediates.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vcmp-zero-bad.s`
Negative floating compare-immediate file showing nonzero, integer, and signed-zero spellings that should not be accepted for `vcmp/vcmpe` zero-immediate forms. It enforces the rule that only exact zero is legal here.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vcvt-bad.s`
Negative fixed-point conversion-immediate suite for `VCVT` between float and signed/unsigned 16/32-bit integer formats, with bad shift/immediate values like `-1`, `0`, `17`, `33`, and huge counts. It is a range-checking regression file for VFP conversion syntax.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vcvt.s`
Positive companion to `vcvt-bad.s`, enumerating accepted immediate ranges for `VCVT` between `f32/f64` and `u16/u32`. The file documents valid boundary values and helps catch off-by-one validation errors.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfma1.s`
Uses raw `.inst` words to distinguish legacy `vmla/vmls/vnmla/vnmls` encodings from newer `vfma/vfms/vfnma/vfnms` in both VFP and NEON, with EABI attributes enabling advanced SIMD and VFPv4. This is primarily an encoding/disassembly regression rather than a mnemonic-parser test.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-bad.s`
Negative VFP syntax file covering illegal writeback/post-index forms for `fstd/fsts/fldd/flds`, invalid `vmrs/vmsr` special-register targets (`MVFR2`), and bogus half-precision conversion operand shapes. It keeps old VFP syntax validation and special-register rules honest.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-bad_t2.s`
Thumb-2 version of the bad VFP addressing cases from `vfp-bad.s`, focusing on illegal pre/post-index memory forms. It isolates Thumb-2 parser/encoder behavior for the same invalid constructs.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-fma-arm.s`
ARM-state wrapper that includes `vfp-fma-inc.s`. Its only role is mode selection so the shared FMA corpus is assembled in ARM state.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-fma-inc.s`
Shared FMA/FMS/VFNMA/VFNMS macro corpus under `.arch armv7-a` and `.fpu neon-vfpv4`, with conditional generation via included `itblock.s`. It tests both unconditional and `eq`-conditional VFP fused multiply-add/sub encodings for `s` and `d` registers.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-fma-thumb.s`
Thumb-state wrapper for `vfp-fma-inc.s`. Like the ARM wrapper, its integration role is to reuse the same opcode matrix under a different ISA mode.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-mov-enc.s`
Covers `VMOV` immediate encoding with condition codes and multiple lexical float spellings, then tests integer-encoded FP bit-pattern moves to `s` registers. It checks both constant-parser behavior and the alternate “raw bit pattern” immediate path.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-overlap.s`
Cross-syntax overlap test showing equivalent VFP and NEON spellings (`fmdrr` vs `vmov`, `fldd` vs `vldr`, `fstd` vs `vstr`, multi-register loads/stores, element moves). It ensures GAS/disassembly keep straight when an encoding has both VFP and NEON spellings and when only VFP syntax is representable.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-syntax-inc.s`
Shared macro-heavy corpus for VFP instructions written in NEON-style unified syntax, including conditional `vmov`, monadic/dyadic ops, zero-immediate compares, `vcvt/vcvtz`, fixed-point conversions with immediates, `vldm/vstm`, and `vldr/vstr`. It depends on `itblock.s` and mainly validates parser normalization plus conditional-form support across ARM/Thumb wrappers.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-syntax.s`
ARM wrapper including `vfp-neon-syntax-inc.s`. It exists solely to assemble the shared syntax corpus in ARM state.

## `sources/binutils-gdb/gas/testsuite/gas/arm/vfp-neon-syntax_t2.s`
Thumb wrapper including `vfp-neon-syntax-inc.s`. It provides the same shared syntax coverage under Thumb-2 mode, where conditional/IT interactions are more delicate.
