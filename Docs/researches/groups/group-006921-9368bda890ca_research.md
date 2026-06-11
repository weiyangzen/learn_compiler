## `sources/llvm-project/llvm/test/MC/Mips/lld-expansion.s`
- Purpose/config/deps/integration: MC disassembly/relocation test for `lld` pseudo expansion on `mips64` vs `mips64r6`, driven by `llvm-mc | llvm-objdump | FileCheck`. It covers stack-relative immediates, very large absolute offsets, symbol/symbol+offset forms, base-register forms, and `.option pic2` GOT-based lowering; key relocations are `R_MIPS_HIGHEST/HIGHER/HI16/LO16` and `R_MIPS_GOT_DISP`.
- Risks/study notes: R6 often rewrites memory operands into address materialization plus `lld 0($reg)`, so this is sensitive to heuristic changes around immediate ranges and temp-register use. Good study file for how non-PIC vs PIC addressing and legacy vs R6 instruction sets diverge.

## `sources/llvm-project/llvm/test/MC/Mips/llvm-mc-fixup-endianness.s`
- Purpose/config/deps/integration: Minimal encoding test that `llvm-mc -show-encoding` places branch fixup bytes in the correct positions for big-endian `mips` and little-endian `mipsel`. The only source instruction is `b foo`, with `A` placeholders marking relocatable bytes.
- Risks/study notes: Coverage is intentionally tiny, so it only guards byte ordering for one PC-relative branch shape. Useful as a sanity check for fixup endianness, not as a broad relocation test.

## `sources/llvm-project/llvm/test/MC/Mips/macro-abs.s`
- Purpose/config/deps/integration: Verifies `abs` macro expansion under `llvm-mc -show-encoding` for same-register and different-register forms. It checks the canonical lowering to `bgez`, a delay-slot `nop` or `move`, then `neg`.
- Risks/study notes: The interesting dependency is operand aliasing: when dest==src the scheduler-visible sequence changes. Good starter file for understanding how MIPS macros exploit the branch delay slot.

## `sources/llvm-project/llvm/test/MC/Mips/macro-aliases-invalid-wrong-error.s`
- Purpose/config/deps/integration: Negative parser/diagnostic test for `subu` alias forms on O32 and N64 triples. It ensures non-constant operands like `%lo($start)`, bare symbols, `end + 4`, invalid register names such as `$a4`, and plain `sp` produce the expected error class and line mapping.
- Risks/study notes: This is tightly coupled to exact diagnostic wording (`unexpected token` vs `unknown token in expression`) and line-number math, so benign parser cleanup can break it. It is mainly about front-end alias validation, not encoding.

## `sources/llvm-project/llvm/test/MC/Mips/macro-aliases.s`
- Purpose/config/deps/integration: Positive alias test showing that `subu` with constant operands is rendered as `ADDiu` with the immediate sign inverted. It exercises both 3-operand and 2-operand spellings, positive/negative constants, and simple expressions on `$4`, `$gp`, and `$sp`.
- Risks/study notes: Checks are on shown instruction fields (`ADDiu`, `Imm`) rather than full encodings, so this is a display/lowering regression test. It pairs naturally with the invalid-case file to define the accepted alias surface.

## `sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm-bad.s`
- Purpose/config/deps/integration: Negative state-machine test for compare-against-immediate branch macros, using `.set noat`, `.set at`, `.set noreorder`, and `.set nomacro`. `blt $a2, 16, foo` must fail without `$at`, then later emit exactly one macro-expansion warning when macros are disabled but still required.
- Risks/study notes: This is sensitive to assembler state interactions and warning de-duplication behavior. It documents that these pseudo branches depend on assembler temporary register availability.

## `sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm.s`
- Purpose/config/deps/integration: Large lowering matrix for immediate compare branch pseudos: `beql/bnel`, signed and unsigned `blt/ble/bge/bgt`, and the likely forms. It verifies immediate materialization into `$1` via `addiu`/`ori`/`lui`, compare lowering through `slt`/`sltu`, and branch fixups of kind `fixup_Mips_PC16`.
- Risks/study notes: The exact instruction selection at 16-bit boundaries is deliberately frozen here, so optimizer or macro heuristics will create wide churn. This file is the best compact map of how LLVM turns compare-with-immediate branch syntax into real MIPS compare plus branch sequences.

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddiv-bad.s`
- Purpose/config/deps/integration: Feature-gating and warning test around 64-bit divide macros across `mips32r2`, `mips32r6`, `mips64r6`, and `mips64r2`. In the visible body the mnemonic under test is `ddivu`, and the file checks both unsupported-CPU errors and zero-divisor warnings.
- Risks/study notes: The visible filename and body do not match, which makes the test easy to misread during maintenance. Diagnostic wording is hard-coded, so any cleanup in warning text will need synchronized test edits.

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddiv.s`
- Purpose/config/deps/integration: Exhaustive signed 64-bit divide macro test for `mips64r2`, with and without `-mattr=+use-tcc-in-div`. It covers 2-operand and 3-operand forms, special cases for `0/1/-1`, many immediate loaders, zero-divisor protection (`bne`+`break` vs `teq`), and result extraction through `mflo`.
- Risks/study notes: The expansion is tightly bound to temp register `$1`, label creation, and the trap-mode policy, so implementation refactors will ripple widely. Study it alongside `macro-ddivu.s` to separate signed-only optimizations like `dneg` from shared divide skeletons.

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddivu-bad.s`
- Purpose/config/deps/integration: Negative/diagnostic counterpart for unsigned 64-bit divide macros. It verifies unsupported CPU errors on 32-bit and R6 targets, plus division-by-zero warnings on `mips64r2`.
- Risks/study notes: Coverage is intentionally narrow and almost entirely about diagnostics, not lowering. It serves as the unsigned mirror of the signed bad-path tests.

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddivu.s`
- Purpose/config/deps/integration: Unsigned 64-bit divide macro matrix, auto-generated by `update_mc_test_checks.py`, for trap and non-trap modes. It validates `ddivu` lowering, zero-divisor handling, immediate synthesis (`lui/ori/dsll/dsrl32`), special-casing of `1`, and `mflo` result collection.
- Risks/study notes: Because checks are autogenerated and dense, the file is authoritative but noisy to review manually. The main semantic contrast from `macro-ddiv.s` is that `-1` is materialized as an immediate divisor rather than optimized through signed negation.

## `sources/llvm-project/llvm/test/MC/Mips/macro-div-bad.s`
- Purpose/config/deps/integration: Bad-path test for 32-bit signed `div` pseudos on R6 vs non-R6 CPUs. It asserts that R6 rejects the macro form and that older CPUs warn on zero divisor and zero-by-zero cases.
- Risks/study notes: This locks in policy rather than encoding, especially the distinction between “feature not enabled” and warning-only behavior. Useful when tracing why legacy divide pseudos still exist outside R6.

## `sources/llvm-project/llvm/test/MC/Mips/macro-div.s`
- Purpose/config/deps/integration: Main signed 32-bit divide macro suite for `mips32r2`, again split by trap mode. It verifies register/register and register/immediate spellings, special rewrites for `0`, `1`, `-1`, constant materialization through `$1`, non-trap branch-to-`break` sequences, and quotient extraction via `mflo`.
- Risks/study notes: This file locks classic branch-delay-slot expansion details and `$tmpN` label generation. It is the 32-bit analogue of `macro-ddiv.s`, with `neg` rather than `dneg` and `div` rather than `ddiv`.

## `sources/llvm-project/llvm/test/MC/Mips/macro-divu-bad.s`
- Purpose/config/deps/integration: Unsigned 32-bit divide diagnostic test, matching the structure of `macro-div-bad.s`. It checks R6 rejection and non-R6 zero-divisor warnings.
- Risks/study notes: Like the other `*-bad` files, it is brittle to warning-text changes and intentionally sparse. Its role is to pin front-end policy, not codegen richness.

## `sources/llvm-project/llvm/test/MC/Mips/macro-divu.s`
- Purpose/config/deps/integration: Unsigned 32-bit divide macro coverage for trap and non-trap modes. It checks `divu` opcode selection, zero-divisor guards, result flow through `mflo`, 2-operand and 3-operand forms, and repeated canonical expansions for different operand arrangements.
- Risks/study notes: The file contains duplicated-looking cases, which improves coverage of spellings but makes maintenance noisy. Compare with `macro-div.s` to see exactly which optimizations depend on signed arithmetic.

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-32bit.s`
- Purpose/config/deps/integration: Tests `dla` constant/address loading while assembling 32-bit triples, even with `.set mips64r2` inside the source. It covers immediate-only forms, base-register forms, non-PIC symbol lowering with `HI16/LO16` fixups, dest==base scratch handling through `$1`, and instruction choices among `addiu`, `ori`, `lui`, `addu`.
- Risks/study notes: The mixed 32-bit target plus 64-bit ISA setting is subtle and easy to misinterpret. This file is most useful for separating 32-bit `dla` behavior from the much larger 64-bit `macro-dla.s`.

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-bad.s`
- Purpose/config/deps/integration: Negative PIC-mode test for `dla` on `mips64`/`mips3` with ABI `n64`. Under `.option pic2`, symbol offsets beyond the supported signed 16-bit range must fail, including forms with base registers and special register `$25`.
- Risks/study notes: This documents an explicit current limitation: “large offset … not currently supported.” If support is later added, this file is one of the places that must change first.

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-pic.s`
- Purpose/config/deps/integration: PIC `dla` lowering test for N64 with and without `+xgot`. It exercises `%got_disp` vs `%got_hi/%got_lo`, `$gp`-relative sequences, `$25` call-specific relocations (`%call16`, `%call_hi`, `%call_lo`), `+8` offset adjustments, base-register addition, and local-label handling.
- Risks/study notes: Relocation-kind choices are ABI-critical and intentionally specific; the inline FIXME notes that GAS handles local-label XGOT cases differently. This is the key file for understanding PIC address materialization and the special status of register `$25`.

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla.s`
- Purpose/config/deps/integration: Huge non-PIC 64-bit `dla` regression suite for `mips64r2` and `mips64r6`. It maps many 64-bit constant regions to exact instruction sequences, then tests base-register forms, symbol fixups through `%highest/%higher/%hi/%lo`, `.set noat` fallback behavior, and temp-register strategies when destination overlaps the base.
- Risks/study notes: This is intentionally brittle because it freezes the assembler’s constant-synthesis heuristics and scratch-register policy in detail. Study it next to `macro-dli.s`: `dla` adds address semantics, relocations, and base-register combination on top of the same core immediate-builder patterns.

## `sources/llvm-project/llvm/test/MC/Mips/macro-dli.s`
- Purpose/config/deps/integration: Pure 64-bit immediate loader test for `dli`, covering the same value-space partitions as `macro-dla.s` but without base registers or relocations. It validates instruction selection among `addiu`, `ori`, `lui`, `dsll`, `dsll32`, and `dsrl32` on `mips64r2` and `mips64r6`.
- Risks/study notes: The matrix is mechanically repetitive but very valuable as an oracle for constant-materialization rules. It is the cleanest study file for LLVM’s 64-bit immediate synthesis without addressing complications.

## `sources/llvm-project/llvm/test/MC/Mips/macro-drem.s`
- Purpose/config/deps/integration: Signed 64-bit remainder macro test on little-endian `mips64el`, with and without trap mode. It lowers through `ddiv`, guards zero divisors by `bne`+`break` or `teq`, reads the remainder with `mfhi`, and special-cases divisor constants `0`, `1`, and `-1` to direct zeroing.
- Risks/study notes: The file duplicates many operand-shape variants, which is good for macro spelling coverage but noisy for maintenance. Compare it with `macro-ddiv.s`: both share divide skeletons, but `drem` validates the `mfhi` result path and remainder-specific constant folds.
