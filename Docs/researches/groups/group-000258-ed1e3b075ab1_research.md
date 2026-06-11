## `sources/binutils-gdb/gas/testsuite/gas/metag/metadsp21ext.s`
Tiny MetaG DSP extension acceptance test. It places two `D`-class instructions in `.text`, varying the first source between `D0.0` and `AC0.0`; dependency/integration is purely the MetaG GAS opcode parser/encoder, with risk that coverage is extremely narrow and only checks these operand forms.

## `sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21.s`
Large MetaG FPU ISA coverage file for GAS, exercising arithmetic, moves, shifts, logical ops, condition codes, immediates, register classes, and memory forms across many `FX.*`, `D*`, `A*`, and pointer operands. It integrates as a broad encoding/regression corpus for MetaG FPU operand decoding; the main study note is that it is exhaustive by pattern rather than semantic flow, so failures usually pinpoint assembler parsing/encoding tables, condition suffix handling, or immediate/addressing-range validation.

## `sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21ext.s`
MetaG FPU extension coverage for higher-level/extended floating-point instructions like `ABS`, `MMOVD/MMOVL`, format conversion, fused/multiply-accumulate families, reciprocal/rsqrt, and `ADDRE/MULRE/SUBRE`. Important configuration is the prefix space (`FD`, `FL`, `FQ`, `FI`, `Z`, `A`, etc.) that selects datatype/rounding/variant encodings; risk is that the file depends entirely on correct suffix interpretation and gives no negative tests.

## `sources/binutils-gdb/gas/testsuite/gas/metag/tls.s`
MetaG TLS relocation syntax test. It exercises `@TLSGD`, `@TLSLDM`, `@TLSLDO`, `@TLSIE`, `@TLSIENONPIC`, and `@TLSLE` through `ADD/ADDT/GETD/MOVT`; integration role is validating GAS relocation parsing and emission for MetaG TLS models, with risk concentrated in paired `HI/LO` relocation matching and PIC vs non-PIC differences.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/allinsn.s`
MicroBlaze all-instruction smoke test for a set of newer or special opcodes (`lbur`, `lhur`, `lwr`, `swapb`, `bsefi`, etc.) plus special-register writes via `mts`. Each symbol is exposed with `.global`, making disassembly/object inspection easier; risk is minimal functional context, but it is useful for checking that GAS accepts and emits each mnemonic/register form.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/endian.s`
Endianness-oriented MicroBlaze data encoding test combining one instruction with `.long` and `.word` literals. Integration role is verifying emitted byte order in code and data sections; study note is that the actual signal is in object bytes, not control flow.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/relax_size.s`
Single-function MicroBlaze size/relaxation test using `braid label` followed by `.size func, . - func`. It checks that relaxation does not corrupt symbol size accounting; risk is that only one forward-branch layout is covered.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/relax_size2.s`
Follow-up MicroBlaze relaxation/size test with one trivial function and one branch-containing function. Important symbols are `func` and `func2`; integration role is verifying `.size` correctness across multiple symbols and mixed relaxed/non-relaxed bodies.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/reloc_strongsym.s`
MicroBlaze function-definition sample with full ELF/MIPS-style metadata directives (`.ent`, `.frame`, `.mask`, `.size`). It integrates as a relocation/symbol-strength baseline for a strong function symbol; risk/study note is that the key behavior is in emitted metadata and reloc/symbol tables rather than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/reloc_weaksym.s`
MicroBlaze weak-vs-strong symbol resolution test: `test_start` is declared weak-ext and aliased to `__def_start`, while `test_start_strong` is a strong alias. `main` calls both, so GAS/linker-facing integration is symbol binding/alias relocation emission; risk is dependence on later test harness/link inspection to prove weak binding behavior.

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/special_reg.s`
Very small MicroBlaze special-register syntax check using `mts rpid, r9` and `tnput rfsl0`. Its role is to validate assembler recognition of named special registers and oddball opcodes; coverage is intentionally minimal.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-branch-delay-1.s`
MIPS 24K scheduler test ensuring a store is not moved into a branch delay slot. The sequence sets up multiple `sw` operations before `beq`; integration role is assembler reordering hazard logic, with the main risk being dependence on `.set reorder` default behavior.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-1.s`
Positive-pattern MIPS 24K “triple store” optimization corpus covering byte/half/word, FP/coproc stores, and macro-expanded store forms, gated partly by `r6`. It exists to drive GAS/objdump behavior around store grouping/optimization windows; study note is that spacing/alignment padding is included to stabilize disassembly output.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-10.s`
Negative/interruption test for triple-store grouping across section switches. Interleaving `.text` and `.data` should prevent any optimization spanning the boundary; risk is entirely in section-state handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-11.s`
Triple-store test for `%gp_rel` addressing after unrelated ALU ops. It checks whether store grouping logic respects GP-relative relocations instead of plain base+offset stores; the relocation-bearing operands are the key symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-2-llsc.s`
Range-check test specifically for `sc` patterns in triple-store logic. The offsets vary around positive and negative boundaries to probe whether GAS considers them groupable; no runtime meaning beyond hazard/optimizer coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-2.s`
Range-boundary test for store grouping across `sb/sh/sw/swr/swl`. The `break` instructions segment cases; risks/study notes center on exact offset-window rules and R6 exclusion for unaligned-word stores.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-3.s`
Edge-case triple-store file covering same-line assumptions, overlapping words/halfwords, and unaligned bases. It is valuable for understanding the optimizer’s safety rules: “safe”, “edge case”, and “unaligned” comments mark intended grouping outcomes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-4.s`
Range-after-alignment test mixing `sb` with wider stores (`sh`, `sw`, `sdc1`). Integration role is validating that grouping logic uses aligned coverage width, not just raw offsets; the repeated `break` blocks isolate cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-5.s`
Mixed-size arbitrary-base triple-store cases, explicitly labeled “safe” or “nop”. It probes whether grouping survives non-stack bases and mixed `sh/sb/sw`; risk is interpretation of comments as expected outcomes rather than executable assertions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-6.s`
Macro-expansion coverage for `usw/ush`, `s.s`, and `s.d` in the triple-store optimizer. Important configuration is `ifndef r6` around legacy macros; integration role is ensuring macro-generated stores participate correctly in grouping.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-7.s`
Further overlap/range/unaligned tests using `sw`, `sh`, and `sdc1` as the middle store. It is a targeted regression matrix for whether adjacent byte stores conflict with a larger store’s covered region.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-8.s`
Checks range after alignment between adjacent offsets, mainly for widely spaced byte-plus-wider-store combinations. Integration role is optimizer safety on 24-byte-ish windows; study note is that comments document intended reasoning more than code flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/24k-triple-stores-9.s`
Another section-boundary interruption case for triple-store detection, this time with two `.data` interruptions between three `sb`s. It exists to ensure no cross-section state leakage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/abs.s`
Macro-expansion test for `abs` with one- and two-operand forms. It is pure GAS macro coverage; padding stabilizes objdump output.

## `sources/binutils-gdb/gas/testsuite/gas/mips/add.s`
Immediate-handling test for the `add` macro, covering small, sign-boundary, and large constants, plus a sanity check for `addu`. Integration role is choosing direct instruction vs macro sequence and correct constant splitting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/addiu-error.s`
Negative diagnostic test for malformed `addiu` uses: out-of-range immediates and illegal operand kinds like raw registers in immediate position. The study note is that expected value lies in assembler error messages, not emitted code.

## `sources/binutils-gdb/gas/testsuite/gas/mips/aent.s`
Debug-symbol metadata test around `.ent` and alternate entry `.aent`. `foo` and `bar` share `.end foo`, so the file checks entry-symbol bookkeeping and size/debug emission rather than instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/align-after-label.s`
Minimal alignment-after-label test. It checks that `.align 2` immediately after `seg1:` is honored before the following instruction and does not corrupt label placement.

## `sources/binutils-gdb/gas/testsuite/gas/mips/align.s`
Boundary test for maximum accepted `.align` value on MIPS (`28`). Integration role is section-fragment/alignment handling; semantic content is just two `nop`s around the directive.

## `sources/binutils-gdb/gas/testsuite/gas/mips/align2.s`
Mixed `.align` behavior across standard MIPS and MIPS16 code, including a separate `.text.a` section. Important configuration is repeated `.set mips16/nomips16`; risk is subtle alignment differences by ISA mode and function type.

## `sources/binutils-gdb/gas/testsuite/gas/mips/align3.s`
Data relocation/alignment test where `foo` and `bar` are both before `.align 2`, then offsets from `start` are emitted. It checks whether alignment after multiple labels preserves identical symbol values for `foo` and `bar`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/allegrex-removed.s`
Instruction-acceptance/removal test for Allegrex trap instructions under `.set noreorder`. It likely ensures formerly supported opcodes remain recognized or are classified consistently, with no surrounding control-flow complexity.

## `sources/binutils-gdb/gas/testsuite/gas/mips/allegrex.s`
Broad Allegrex ASE coverage: bitfield ops, sign-extension helpers, byte-swap/bit-reverse, multiply-accumulate, min/max/rotates, icache/dcache ops, debug return, and DR/IC register transfers. Integration role is GAS parser/encoder validation for PSP-specific opcodes and operand forms; padding exists only for stable disassembly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/alnv_ps-swap.s`
Delay-slot swapping test with `alnv.ps`, especially when the shift register is `$3` or `$31`. It checks whether branch/jalr reordering logic treats this FP instruction safely in delay slots.

## `sources/binutils-gdb/gas/testsuite/gas/mips/and.s`
Macro-expansion coverage for `and` immediates plus related `nor/or/xor` special cases. It validates constant folding and instruction selection for bitwise-immediate macros across signed/unsigned-looking literals.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ase-errors-1.s`
Large negative/positive configuration test for many MIPS ASEs on 32-bit non-microMIPS: `dsp`, `dspr2`, `mcu`, `mdmx`, `mips3d`, `mt`, `smartmips`, `virt`, `eva`, `crc`, `ginv`, and EVA R6 pair ops. The important symbols are the `.set` state changes and commented expectations; integration role is assembler feature gating and diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ase-errors-2.s`
64-bit counterpart to `ase-errors-1.s`, checking the same families under MIPS64 rules where some operations become legal (`ldx`, `crc32d`, `dmfgc0`). It is chiefly a feature-matrix regression file for GAS option-state validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ase-errors-3.s`
microMIPS 32-bit ASE gating test. It highlights unsupported combinations like MDMX/MIPS3D/SmartMIPS on microMIPS and the microMIPS-specific DSPr1 64-bit restriction.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ase-errors-4.s`
microMIPS 64-bit ASE gating variant. It mirrors the previous file but under MIPS64R2 assumptions, ensuring GAS distinguishes “supported on MIPS64” from “not supported in microMIPS mode”.

## `sources/binutils-gdb/gas/testsuite/gas/mips/at-1.s`
Extensive `$at` register override test for load/store macro expansion. By repeatedly changing `.set at=<reg>` and using offsets that force macro sequences, it validates whether GAS honors alternate assembler-temporary choices without clobbering live operands.

## `sources/binutils-gdb/gas/testsuite/gas/mips/at-2.s`
Corner-case `$at` test using `$0`, `$1`, `$26`, and `$27` while forcing large offsets. It is mainly a robustness test for invalid/problematic temporary-register choices in macro expansion.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-0.s`
Minimal `.gnu_attribute 4,0` emission test. It verifies that GAS can emit GNU attribute tag 4 with value 0; semantics depend on external ABI conventions, not this file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1-mfp32.s`
Single-directive GNU attribute emission test for tag 4 value 1 under an `mfp32`-named scenario. Integration role is attribute encoding/merging behavior in the MIPS backend.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1-mfp64.s`
Same minimal attribute test for a configuration expected to pair with `mfp64`. The visible source only emits the attribute, so all interesting behavior is in object metadata.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1-mfpxx.s`
Attribute-only test for tag 4 value 1 in an `mfpxx`-named variant. It exists to compare backend-generated ABI flags/diagnostics across command-line FP modes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1-msingle-float.s`
Attribute emission test for tag 4 value 1 in a single-float scenario. The source itself is trivial; integration is with ELF attribute notes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1-msoft-float.s`
Attribute-only MIPS soft-float case using tag 4 value 1. Risk/study note: the filename implies a scenario that may intentionally compare emitted attributes against option-derived ones.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-1.s`
Baseline GNU attribute tag 4 value 1 test with no extra context. Useful as a control case for attribute parsing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-2-mdouble-float.s`
Minimal `.gnu_attribute 4,2` test in a double-float-named scenario. Integration is metadata-only.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-2-msoft-float.s`
Same tag/value pair under a soft-float-named case. It likely exists to verify conflict handling between explicit attributes and ABI options.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-2.s`
Baseline attribute test for tag 4 value 2. No code, only note emission.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-3-mhard-float.s`
Attribute-only test for tag 4 value 3 in a hard-float scenario. Visible content is trivial but ABI-significant.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-3.s`
Baseline `.gnu_attribute 4,3` case. Useful as a control for object metadata comparisons.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-4.s`
Single-directive test for GNU attribute tag 4 value 4. Integration role is attribute parser/encoder coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-5-64.s`
Attribute tag 4 value 5 in a 64-bit-named scenario. Only object metadata matters here.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-5-msingle-float.s`
Same tag/value under a single-float-named variant. The test likely interacts with command-line ABI state in surrounding harness logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-5-msoft-float.s`
Same minimal attribute for a soft-float case. No code-level dependencies beyond GNU attribute support.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-5.s`
Baseline tag 4 value 5 attribute file. Pure metadata regression.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-6-64.s`
Minimal attribute file for tag 4 value 6 under a 64-bit naming variant. Important only for ELF attributes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-6-msingle-float.s`
Same attribute in a single-float context. The source is intentionally minimal to isolate attribute handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-6-msoft-float.s`
Same tag/value under a soft-float-named scenario. Integration is with attribute conflict/merge rules.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-6-noodd.s`
Attribute-only test for tag 4 value 6 with a filename implying odd-FPR constraints. The visible source contributes only the explicit attribute.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-6.s`
Baseline `.gnu_attribute 4,6`. Pure assembler metadata coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-7-64.s`
Minimal tag 4 value 7 attribute case with a 64-bit naming hint. No executable content.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-7-msingle-float.s`
Filename suggests value 7 testing, but the visible directive is `.gnu_attribute 4,6`; this looks intentionally suspicious or a fixture bug. Study note: this mismatch is likely the point of the test or an easy source of confusion.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-7-msoft-float.s`
Same mismatch pattern as the previous file: filename says `4-7`, content emits `4,6`. That makes it useful for catching harness assumptions based on filenames rather than source contents.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-7-odd.s`
Minimal attribute test for tag 4 value 7 in an odd-FPR-named case. Only ELF attribute emission is visible.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-4-7.s`
Baseline `.gnu_attribute 4,7` case. Serves as the clean control for the two mismatched `4-7-*` fixtures above.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-abi-fp-1.s`
Named-constant attribute test using `Tag_GNU_MIPS_ABI_FP`. Integration role is symbol-name parsing for `.gnu_attribute` tags.

## `sources/binutils-gdb/gas/testsuite/gas/mips/attr-gnu-abi-msa-1.s`
Named-constant attribute test for `Tag_GNU_MIPS_ABI_MSA`. This is a metadata parser/encoder case, not an instruction test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/baddata1.s`
Negative/diagnostic data test using `.byte x` and `.byte x+1` for symbol-sized values that obviously exceed one byte. It exists to confirm relocation/value-range diagnostics in data directives.

## `sources/binutils-gdb/gas/testsuite/gas/mips/beq.s`
Macro-expansion and range test for `beq`/`bne`, including immediate comparisons, local/external targets, and overflowed branches that should become jumps when not R6. Important configuration is the `.space 0x20000` used to force long-range cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/bge.s`
Macro coverage for signed relational branches `bge`/`bgt` with register and immediate operands. It checks correct comparison lowering and external-target handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/bgeu.s`
Unsigned counterpart for `bgeu`/`bgtu`, including the special semantic case where comparing against zero is trivially true/false. Integration role is macro lowering correctness for unsigned branch pseudos.

## `sources/binutils-gdb/gas/testsuite/gas/mips/blt.s`
Signed less-than pseudo-branch test for `blt`/`ble`, mirroring `bge.s`. Important study note: register-vs-immediate lowering differs, which is why both forms appear.

## `sources/binutils-gdb/gas/testsuite/gas/mips/bltu.s`
Unsigned `bltu`/`bleu` pseudo-branch coverage. Like the other branch-pseudo files, it is primarily about assembler macro selection and target reachability.

## `sources/binutils-gdb/gas/testsuite/gas/mips/bltzal.s`
Compact feature test for branch-and-link variants across ISA modes: classic `bltzal/bgezal`, MIPS2 likely forms, and microMIPS short forms. It validates mnemonic availability under `.set mips2` and `.set micromips`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-absolute-addend.s`
Tests branches to absolute symbols plus addends, with `bar` defined via `.set` to an absolute address. Integration role is relocation/addend encoding for `b`, `bal`, `bltzal`, `beqz`, and `bnez`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-absolute.s`
Same absolute-branch coverage without explicit addends. This isolates absolute-symbol target handling from addend folding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-addend-micromips.s`
Mixed ISA-mode branch-addend test from microMIPS code into non-microMIPS `foo`, using `bal` with `+0x10000` addends. Important configuration is `.set noreorder` and explicit ISA switches, which make mode-bit/relocation handling the core concern.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-addend.s`
Inverse of the previous case: non-microMIPS `bar` branches with addends to microMIPS `foo` and itself. It validates GAS’s branch relocation logic across ISA-mode boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-extern.s`
Minimal external-branch test. A single `b bar` inside an `.ent foo` function checks relocation emission to an undefined symbol.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-likely.s`
Sanity checks for branch-likely pseudo families (`beql/bnel`, `bgel/bgtl`, `bltl/blel`, and unsigned variants) against local and external labels. It exists to ensure GAS still lowers these deprecated-style pseudos consistently.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-1.s`
Local-branch resolution test where both caller and callee are microMIPS. It mixes `beqzc`, `b`, and `beqz` to verify local target encoding choices inside one ISA mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-2.s`
Local-branch test from non-microMIPS code to a microMIPS-local `foo`, using `b`, `bne`, `bgezal`, and `bltzal`. The main integration concern is how GAS chooses interlinking/relocations for local cross-mode targets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-3.s`
R6-specific local branch test using `bc` and `beqzc` from non-microMIPS code to a microMIPS `foo`. It isolates newer compact branch forms in a cross-mode local-target setting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-4.s`
Simple `bal foo` local-branch test across non-microMIPS to microMIPS sections. Useful as a compact regression for link-type call branches.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-5.s`
MIPS16 local-branch coverage to a non-MIPS16 target using `b`, `beqz`, and `bteqz`. The important configuration is `.set nomips16` for `foo` then `.set mips16` for `bar`, stressing interworking branch generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-6.s`
Broader microMIPS local-branch matrix to non-microMIPS `foo`, including `beqzc`, `beqz`, `bgezal`, `bgezals`, `bltzal`, `bltzals`, and `bals`. It is a focused interworking and compact-branch encoding regression set.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-7.s`
microMIPS `bal foo` to non-microMIPS local target. Minimal interworking call-branch test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-n32-2.s`
N32 ABI variant of the local branch-cross-mode test from non-microMIPS to microMIPS. The visible code mirrors `branch-local-2.s`; differences matter in relocation/ABI encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-n32-3.s`
N32 ABI R6 variant using `bc` and `beqzc` to a microMIPS local symbol. It specifically checks ABI-sensitive relocation behavior for compact branches.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-n64-2.s`
N64 ABI version of the cross-mode local-branch test. Same visible branch mix as the non-N64 case, but object relocation formats differ.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-local-n64-3.s`
N64 ABI R6 compact-branch variant. It is the 64-bit analogue of `branch-local-3.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-1.s`
Tests `bal` to nearby local labels placed before and after the call site with fixed spacing. It helps verify branch target calculation to local non-global labels in the same section.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-2.s`
Similar to the previous file but with global labels `g1..g6`. Integration role is verifying relocation/disassembly treatment for global in-file branch targets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-3.s`
Delay-slot hazard test around `ctc1` and FP compare instructions. Comments explicitly distinguish cases that should force `nop`-filled slots from cases where instruction swapping remains safe.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-4.s`
PC-relative overflow test across `.text` and `.init` with large spacing. It ensures local and global branches across sections do not incorrectly report overflow when legal relocations exist.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-misc-5.s`
Branch-to-undefined and cross-section-local-symbol test. `b .Ldata` targets a defined local symbol in `.data`, while `x2` is undefined; the file is about relocation classification, not execution.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-section.s`
Simple cross-section branch test from `.text` `foo` into `.init` `bar`. Integration role is relocation/section-symbol handling for branch pseudos.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-2.s`
microMIPS branch-delay swapping test built with `.rept count` to create distance and then a final `j ext`. It likely checks that an `addu` is or is not swapped into a jump delay slot after a large repeated block.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap-3.s`
Delay-slot swap legality test for `jal` and `jr` with `addiu` using small immediates, symbolic values, and boundary constants. `.set foo`/`.set bar` give absolute constants to see whether GAS treats the delay-slot instruction as safe to move.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-swap.s`
Tiny likely-branch swap test under `.set mips2`. It checks whether a following `b` can be rearranged with `beqzl` self-branches.

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-weak.s`
Weak-symbol branch test with configurable `align`. `bar` is both global and weak, so the file checks branch relocation behavior when the target may be weakly bound.

## `sources/binutils-gdb/gas/testsuite/gas/mips/break-error.s`
Negative diagnostic file for `break` immediate ranges and illegal operand kinds. It exists purely to verify assembler error reporting.

## `sources/binutils-gdb/gas/testsuite/gas/mips/break20.s`
20-bit encoding test for `break` and `sdbbp`, including two-operand forms. It ensures GAS accepts and encodes extended breakpoint immediates correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/brtr-opt.s`
Macro-optimization test for division/remainder/multiply-overflow pseudos across default, `mips1`, and `mips2` settings. XOR placeholders are deliberately inserted to stabilize scheduling and avoid implicit `nop` differences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/c0.s`
Exhaustive raw-coprocessor opcode test for `c0`/`cop0` with low 6-bit values and values offset by `0x1000000`. It is an encoding/disassembly corpus for generic coprocessor instruction syntax.

## `sources/binutils-gdb/gas/testsuite/gas/mips/c1.s`
Same exhaustive raw-opcode coverage for `c1`/`cop1`. Integration role is parser and objdump round-trip support for generic coprocessor-1 encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/c2.s`
Generic raw-opcode test for `c2`/`cop2`. No control flow; all signal is in emitted encodings.

## `sources/binutils-gdb/gas/testsuite/gas/mips/c3.s`
Generic raw-opcode test for `c3`/`cop3`, mirroring the prior files. Useful for coprocessor-3 disassembly table coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cache.s`
Offset-range test for `cache` or `pref` (via macro substitution), with different accepted ranges for R6, microMIPS, and standard MIPS, and optional `.set at` to allow macro expansion. It validates operand-range rules and how GAS falls back to extended address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/mips/call-nonpic-1.s`
Minimal non-PIC call sequence using `la $25,foo` then `jalr $25`. It is a baseline for call relocation emission outside SVR4 PIC scaffolding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cfi-n64-1.s`
Small CFI/unwind test for an N64-style function using `.cfi_startproc/.cfi_endproc` around a trivial `jr $31`. Integration role is `.cfi` directive emission within MIPS function metadata.

## `sources/binutils-gdb/gas/testsuite/gas/mips/comdat-reloc.s`
COMDAT relocation test with two grouped text sections: `foo` and `bar`, both keyed on `bar`, with `%got(foo)` and `%lo(foo)` references inside `bar`. This checks that relocations against COMDAT function symbols are emitted correctly in grouped sections, especially under `.abicalls` and `.cpload`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-1.s`
Compact EH entry test using `.cfi_sections .eh_frame_entry`, `.cfi_personality_id`, and `.cfi_fde_data 0x4,0x40`. It verifies that GAS can emit MIPS compact unwind metadata without LSDA.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-2.s`
Compact EH test using an explicit personality symbol reference via `DW.ref.__gnu_compact_pr2` in COMDAT data. Integration role is relocation-bearing personality emission in compact unwind entries.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-3.s`
Variant of compact EH with extra `.cfi_fde_data` bytes (`0x3,0x5`). It likely checks multi-byte compact unwind descriptors beyond the base case.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-4.s`
Compact EH plus inline LSDA test using `.cfi_lsda` and `.cfi_inline_lsda 2`, with explicit landing-pad table labels (`$LEHB*`, `$LEHE*`). It is a good study file for how GAS encodes inline LSDA ranges in MIPS compact unwind format.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-5.s`
Same inline-LSDA scenario as the previous file, but with an external personality symbol reference instead of just personality ID. It combines COMDAT personality data and inline LSDA emission.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-6.s`
Compact EH file combining inline LSDA with extended `.cfi_fde_data`. It stresses that both optional descriptor bytes and LSDA data can coexist.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-7.s`
Negative-ish compact EH state test using `.cfi_def_cfa_offset -32` and later restoring to `0`. It probes whether unusual CFA offsets are accepted in `.eh_frame_entry` mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-err1.s`
Compact EH error case: `.cfi_inline_lsda 1` appears after `.cfi_endproc`, which should be invalid. This file is meant to trigger assembler diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-err2.s`
Another compact EH misuse case, changing `.cfi_sections` from `.eh_frame_entry` to `.eh_frame` inside an active proc. It is a pure state-machine diagnostic test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0-names.s`
CP0 register-name disassembly coverage using `mtc0` over register numbers 0..31. The important dependency is objdump’s CP0 naming style tables rather than GAS encoding complexity.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0b.s`
Basic CP0 branch test with `bc0f` and `bc0t`. It is a minimal encoding/disassembly check for coprocessor-0 branch instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0bl.s`
Likely-branch counterpart for CP0 using `bc0fl` and `bc0tl` under `.set noreorder`. Delay slots are explicit to stabilize output.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0c.s`
Coverage for `ctc0` and `cfc0` across all CP0 register numbers. It serves both assembler operand parsing and disassembler naming verification.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0m.s`
Coverage for `lwc0` and `swc0` across all register numbers. The file is about memory-format coprocessor-0 instruction syntax, not realistic execution.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp0sel-names.s`
Extensive CP0 select-field disassembly test using `mtc0 $0,$reg,sel` for many `(reg,sel)` combinations. It exists to validate objdump naming tables for nonzero CP0 select codes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp1-names.s`
CP1 control-register naming/disassembly coverage using `ctc1` and `cfc1` over 0..31. Integration is mostly with disassembler naming and parser completeness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2-64.s`
64-bit CP2 register transfer coverage using `dmtc2`/`dmfc2` over all registers. It ensures GAS accepts 64-bit coprocessor-2 transfer forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2.s`
Broad CP2 register-transfer coverage: `mtc2/mfc2/ctc2/cfc2` for all CP2 register numbers. Like related files, it is a parser/disassembler corpus.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2b.s`
Minimal `bc2f/bc2t` branch test for coprocessor 2. Useful for encoding and branch delay-slot display.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2bl.s`
Likely-branch variant for coprocessor-2 branch instructions. Explicit `xor` delay-slot filler is present for deterministic disassembly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2d.s`
Coverage for `ldc2` and `sdc2` over all CP2 register numbers. This is primarily a raw encoding matrix.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp2m.s`
Coverage for `lwc2` and `swc2` over all CP2 register numbers. Like other coprocessor matrix files, it tests acceptance and naming, not semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp3.s`
CP3 transfer/control coverage over all register numbers. It mirrors `cp2.s` for the fourth coprocessor slot.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp3b.s`
Minimal `bc3f/bc3t` test. Integration role is simple branch encoding/disassembly for coprocessor 3.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp3bl.s`
Likely-branch CP3 variant with explicit delay slots. Same role as `cp0bl.s`/`cp2bl.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp3d.s`
Coverage for `ldc3` and `sdc3` across all CP3 registers. It is a straightforward encoding table exercise.

## `sources/binutils-gdb/gas/testsuite/gas/mips/cp3m.s`
Coverage for `lwc3` and `swc3` across all CP3 registers. No external dependencies beyond the MIPS assembler/disassembler tables.

## `sources/binutils-gdb/gas/testsuite/gas/mips/crc-err.s`
Negative diagnostics for CRC ASE operand restrictions. It intentionally varies destination/source registers away from the legal pattern, so expected value is in error messages.

## `sources/binutils-gdb/gas/testsuite/gas/mips/crc.s`
Positive CRC ASE test for `crc32b/h/w` and complemented variants. This is a small acceptance corpus for MIPS R6 CRC instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/crc64-err.s`
Negative diagnostics for 64-bit CRC forms `crc32d/crc32cd`, again using illegal register combinations. It complements `crc64.s` by checking validation logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/crc64.s`
Positive MIPS64 CRC test for `crc32d` and `crc32cd`. Like `crc.s`, it is strictly an encoding acceptance file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/daddi.s`
Immediate-range test for `daddi`/`dadd` across microMIPS and standard MIPS with conditional `.set at`. It checks when direct encoding is legal and when macro expansion is required for 64-bit add-immediate forms.

## `sources/binutils-gdb/gas/testsuite/gas/mips/debug-label-end.s`
Debug metadata test involving `.ent`, `.aent`, and `.end` over `foo/bar`, plus a separate `baz`. It likely verifies symbol end markers and alternate-entry debug records.

## `sources/binutils-gdb/gas/testsuite/gas/mips/delay.s`
Small FP pipeline/delay example: moves to `$f0/$f2` followed by `cvt.d.w`. It is a scheduler/disassembly stabilization fixture more than a semantic test.

## `sources/binutils-gdb/gas/testsuite/gas/mips/div.s`
Macro-expansion matrix for `div`, `divu`, `rem`, and `remu`, with register and many immediate cases including boundary values. Integration role is selecting direct ops vs synthesized sequences and handling divide-by-constant special cases.

## `sources/binutils-gdb/gas/testsuite/gas/mips/div64.s`
64-bit analogue for `ddiv/ddivu/drem/dremu`. Small but enough to confirm 64-bit macro handling stays separate from 32-bit rules.

## `sources/binutils-gdb/gas/testsuite/gas/mips/dla-reloc.s`
Relocation-syntax coverage for the 64-bit `dla` pseudo, including `%lo/%hi`, constants, base-register forms, addends, and nested `%neg(%gp_rel(...))`. It is a useful study file for which relocation operators GAS accepts in `dla` contexts.

## `sources/binutils-gdb/gas/testsuite/gas/mips/dla-warn.s`
Single-line warning/diagnostic trigger for `dla $2, foo`. The visible source suggests the interesting behavior is a warning about using `dla` in a context where a different pseudo may be preferred.

## `sources/binutils-gdb/gas/testsuite/gas/mips/dli.s`
Large constant-materialization test for `dli`, spanning many signed/unsigned-looking 64-bit patterns and masking edge cases. This is a core regression corpus for GAS’s multi-instruction constant synthesis algorithm.

## `sources/binutils-gdb/gas/testsuite/gas/mips/dot-1.s`
Dot-expression/PC-relative arithmetic test using `.`, labels, and `%lo(...)` around current-location differences. Integration role is expression folding and relocation choice for local symbol arithmetic inside instructions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ehword.s`
Single-directive test for `.ehword`. It validates assembler support for exception-handling word relocations against a typeinfo symbol.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-consthilo.s`
Constant `%hi/%lo` relocation pairing test under strict settings (`.set nomacro`, `.set noat`). It uses `.equ addr, 0xdeadbeef` and a manual `lui`/`lb` pair to ensure constant hi/lo fixups are emitted correctly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel-got-n32.s`
Large N32 GOT-relocation corpus covering `la`, `lw`, `ulw`, calls, local/global data, local/global functions, and filled delay slots that also carry relocations. It is an integration-heavy test for GOT, GP-relative, and call relocation emission under N32; the study note is that section-local labels (`.Lfn`) and globals are deliberately mixed to exercise symbol-class differences.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel-got-n64.s`
N64 analogue of the previous file, switching to `dla/ld/sd` while keeping the same symbol/layout patterns. Its main purpose is verifying 64-bit relocation forms and delay-slot handling under N64 GOT semantics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel.s`
Classic `%hi/%lo` relocation pairing test over local labels and an absolute-equated symbol `l2 = l0+49150`, including nested parentheses and addends near `0x8000` carry boundaries. This is a good study file for understanding MIPS hi/lo carry adjustment rules.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel10.s`
Tests `%neg(%gp_rel(...))`, `%got_page`, and `%got_ofst` relocation syntax in GP setup and page-offset addressing. Integration role is correct emission of newer MIPS GOT-page style relocations and paired GP initialization fixups.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel11.s`
64-bit absolute-address materialization test using `%highest/%higher/%hi/%lo`, including with large addends and a final load from data label `l1`. It is a concentrated check of four-part relocation sequences for 64-bit addresses.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel12.s`
Small test combining `lui %hi(l2)`, `la l1`, and `addiu %lo(l2)` with a large `.space` gap before data definitions. It likely verifies that mixed pseudo/manual materialization and forward data labels yield correct relocations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel13-mips16.s`
MIPS16 GOT/LO relocation test using `move $2,$28` as GP setup and references to `.data`, `.lcomm`, and `.rdata` symbols. It is the MIPS16 counterpart to standard-mode GOT relocation fixtures.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel13.s`
Standard-MIPS GOT relocation test for `%got` and `%lo` against `.data`, `.lcomm`, and `.rdata` symbols plus an addended GOT reference. Integration role is symbol-class-sensitive GOT entry generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel14.s`
Tests `%call16(bar)` plus a local-label `la` separated by an unrelated `addiu` to avoid load-delay macro artifacts. This isolates relocation generation from scheduler-inserted nops.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel15.s`
Tiny GP-relocation/prologue interaction test using `lui %hi(%neg(%gp_rel(foo)))` followed by stack adjustment. It likely checks that GP-related fixups coexist with following instruction fragments without misassociation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel16.s`
Long-gap test ending with `ld $4,foo+8` into a `.rodata` object. The repeated `nop`s force relocation/displacement edge conditions for literal addressing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel17.s`
Simple common-symbol relocation test: `la $4,x` with `.comm x,12`. It validates how GAS treats common symbols in address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel18.s`
Spacing-heavy call relocation test with two `jal foo` after many `nop`s. The distance likely matters for relaxation or relocation-class choices.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel19.s`
PIC `.abicalls` test for `la` into a mergeable string section symbol with addends (`L2`, `L2+2`, `L2+0xc000`). It verifies relocation behavior for addresses into mergeable/string sections.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel2.s`
Mixed relocation test combining floating `li.d/li.s` literal handling with small-data symbol loads under `.set nomacro`. It stresses both constant-pool/literal relocation emission and direct small-data accesses.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel20.s`
Carry-boundary test for `%hi/%lo` pairs against `foo` and a large `.bss` symbol `bar`, especially around `+0x80000` addends. It checks hi-part adjustment across section-relative distances.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel21.s`
Data-relocation test using `.gpword foo` and `.8byte bar - foo` under `.abicalls`. It validates GP-relative data directives and 64-bit difference relocations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel22.s`
Expression-folding test combining `.eqv` constants with nested `%lo/%neg/%gp_rel(...)` operators, both before and after symbol/constant definitions. It is useful for studying when GAS requires symbol finalization vs when it can fold early constants.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel23.s`
Minimal `.cpsetup` relocation test under `.abicalls`. The visible code is just `_foo` function setup, so the object’s relocation records are the point.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel24.s`
Minimal `.gpdword` directive test referencing `foo` and `bar`. It validates 64-bit GP-relative data relocation directives.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel25.s`
Minimal `.cpload $25` test under `.abicalls`. Integration role is ensuring the pseudo emits the expected relocations/instruction sequence in isolation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel26.s`
Large COMDAT text/rodata relocation stress file with `.cpload`, `%got`, `%call16`, local branches, and a grouped read-only table containing `.gpword $L924`. It is a complex integration test for relocations inside COMDAT group members, especially with mixed local/global/table-driven control flow.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel27.s`
Self-referential local-label relocation test using `li %hi(.L0)`, `addiu %lo(.L0)`, and a branch back to `.L0`. It verifies that hi/lo relocation pairing works with nearby local labels and reuse after definition.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel28.s`
“Everything reloc” stress test for `ld/sd` or `lld/scd` with nearly every MIPS relocation operator accepted in memory operands. Many combinations are semantically odd, but that is intentional: it validates operand parser acceptance and relocation emission breadth.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel29.s`
64-bit constant materialization using `%highest/%higher/%hi/%lo` against an absolute `.eqv bar`. It is a compact absolute-expression analogue of `elf-rel11.s`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel3.s`
Data relocation test with object symbols `x` and `b`, where `b` contains words referencing `b+4` and `x`. It checks symbol-relative data fixups and symbol sizing in pure data sections.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel30.s`
Relocation-operator acceptance test against two `.eqv` constants `c1` and `c2`, across `call_*`, `got_*`, `gp_rel`, TLS, and related operators. Important study note: both constants are identical values, so the differentiation is “defined early vs later” rather than numeric content.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel4.s`
Small-data `la` relocation test in `.sdata`, with accesses to `a` and addended addresses. It focuses on how `la` behaves for nearby small-data objects and addends inside the same section.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel5.s`
Older/simpler GOT relocation matrix for local/global data symbols across two data blocks. It is a reduced predecessor to the larger N32/N64 GOT tests, useful for basic GP/GOT symbol-class coverage.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel6.s`
MIPS16 `%gprel` relocation test against nearby `.sdata` bytes. It checks how GP-relative addressing works in MIPS16 mode, including addended references.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel7.s`
Load relocation test into a custom mergeable section `.barsec`, accessing `bar` and `frob` with addends. It validates section-symbol and offset handling outside ordinary `.data`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel8-mips16.s`
MIPS16 relocation syntax test covering `%hi/%lo`, `%got`, `%call16`, `%gprel/%gp_rel`, and the “register-looking” `$fprel` constant name. It is a good parser study file because it intentionally mixes spacing/parentheses styles.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel8.s`
Standard-MIPS counterpart to the previous file, additionally covering `%call_hi/%call_lo`, `%got_hi/%got_lo`, and `%got_disp`. Integration role is broad relocation syntax parsing and paired-relocation lowering.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel9-mips16.s`
MIPS16 GOT and `%gprel` range/addend test with distant `.data` symbols and nearby `.sdata` symbols. It is useful for understanding when GOT entries are reused versus when addends require distinct handling.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel9-mips16e2.s`
MIPS16e2-flavored version of the previous test, with slightly different register syntax and explicit padding/alignment. Same integration role: GOT and GP-relative relocation correctness in compressed ISA mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel9.s`
Standard-MIPS version of the GOT/addend test for `l1`, `l2`, and `%gp_rel` small-data symbols `l3..l5`. It stresses addend thresholds like `0x7ff0`, `0xfff0`, and `0x18000`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf_e_flags.c`
Reference C source that produced `elf_e_flags.s`, documenting why the generated assembly uses the 4650-specific `mul` and enough trailing padding. It is not part of GAS input directly but provides provenance and intent for the adjacent assembler fixture.

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf_e_flags.s`
Compiler-generated MIPS assembly used to test ELF `e_flags` and architecture-specific instruction emission, especially that `mul` stays a real 4650 instruction under the right flags. Important symbols are `foo`, `main`, and the prologue metadata directives; integration role is object-header/ISA-flag verification plus macro suppression around returns.

## `sources/binutils-gdb/gas/testsuite/gas/mips/empty.s`
Intentional empty fixture. It exists for harness cases that only need assembler invocation and object creation, with no instruction content.

## `sources/binutils-gdb/gas/testsuite/gas/mips/eret-1.s`
Hazard/reordering test around `eret` and `deret`, mixing branches before/after them and toggling `.set noreorder`. It checks that GAS treats exception-return instructions with the required scheduling restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/eret-2.s`
Smaller reorder-state test for `eret`, explicitly switching between `.set noreorder` and `.set reorder` around loops. The study note is that placement of `eret` relative to reordering mode is the whole point.

## `sources/binutils-gdb/gas/testsuite/gas/mips/eret-3.s`
Basic encoding/control-flow test with a trivial `foo` containing `eret` and a normal `bar` function with branch/store/jr sequence. It likely compares how GAS handles `eret` in function metadata and disassembly versus ordinary code.

## `sources/binutils-gdb/gas/testsuite/gas/mips/eva.s`
Very large Extended Virtual Addressing coverage file for loads/stores, cache/pref EVA forms, and R6 `llwpe/scwpe`, spanning many immediate ranges, symbolic operands, registerless forms, and legacy `lwle/lwre/swle/swre` guarded by `ifndef r6`. Integration role is operand-range validation and relocation parsing for EVA-specific opcodes; study note is that the matrix is systematic, so failures are usually range-rule or syntax-table issues.

## `sources/binutils-gdb/gas/testsuite/gas/mips/expr1.s`
Expression parsing test inside memory operands, mixing `%lo`, arithmetic, and redundant parentheses. It is a compact grammar/regression file for instruction-operand expressions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ext-ill.s`
Negative diagnostic test for illegal `ext/dext/dextm/dextu` width/position combinations. No runtime semantics; value is in operand validation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/fix-rm7000-1.s`
RM7000 hazard workaround test around `dmult` and subsequent loads/moves. It lives in a named text section and is intended to drive GAS’s CPU-specific scheduling/fixup logic.

## `sources/binutils-gdb/gas/testsuite/gas/mips/fix-rm7000-2.s`
Broader RM7000 workaround matrix using `dmult/dmultu` interleaved with many load types (`lb`, `lhu`, `ll`, `lld`, `lwr`, etc.). It checks that the assembler inserts or preserves the right spacing/hazard avoidance for multiple load classes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/fpr-asm-names.s`
Assembler-side named-FPR coverage across several ABI models (`ABI_32`, `ABI_O64`, `ABI_N32`, `ABI_64`, `EABI32`, `EABI64`). Important configuration is the `MIPS_SIM` conditional assembly; this file validates that ABI-specific alias names map to the right physical FPRs.

## `sources/binutils-gdb/gas/testsuite/gas/mips/fpr-names.s`
Disassembly-side coverage for numeric FPR names `$f0..$f31` via repeated `mtc1`. It is a simple objdump naming fixture.

## `sources/binutils-gdb/gas/testsuite/gas/mips/fpxx-oddfpreg.s`
Short ABI constraint test using odd-numbered FPR `$f1` with `mtc1/mfc1/lwc1/swc1`. It likely checks diagnostics or attribute handling for FPXX/odd-FPR restrictions.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ginv-err.s`
Negative diagnostics for `ginvi/ginvt`, using bare immediates and invalid argument forms. It complements the positive `ginv.s` acceptance file.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ginv.s`
Positive coverage for MIPS R6 GINV instructions: `ginvi` and `ginvt` with legal operands/immediates. Small acceptance corpus only.

## `sources/binutils-gdb/gas/testsuite/gas/mips/global-local-symtab.s`
Symbol-table classification test with one global object `foo` and one local object `bar`, both in `.data`. It focuses on ELF symbol binding/type/size emission, not instruction encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/gpr-asm-names.s`
Assembler-side named-GPR coverage, switching between OLDABI and newer ABI register naming sets. The file exists to ensure GAS accepts ABI-appropriate aliases like `$a4..$a7` only in the right naming mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/gpr-names.s`
Disassembly-side numeric GPR naming coverage using `lui` on `$0..$31`. Simple but useful for objdump naming tests.

## `sources/binutils-gdb/gas/testsuite/gas/mips/hilo-diff.s`
Stress test for `%hi/%lo` on differences of local symbols, both forward and backward, across carry boundaries near `0x8000` and larger distances. It is a strong study file for how GAS computes hi/lo pairs on relocatable local differences without external symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mips/hwr-names.s`
Coverage for `rdhwr` numeric hardware-register names 0..31, plus R6 select-field forms when `r6` is defined. Integration is mainly with parser/disassembler naming tables.

## `sources/binutils-gdb/gas/testsuite/gas/mips/illegal.s`
Tiny negative test for illegal raw operands: `move 1,2` and `c.eq.s 1,2` omit required register syntax. This is pure parser diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/insn-isa-mode.s`
ISA-mode bit test where non-microMIPS code takes `la $3,test2+2`, then `.set micromips` defines `test2`. It checks whether symbol addresses encode ISA mode correctly when referenced from another mode.

## `sources/binutils-gdb/gas/testsuite/gas/mips/insn-opts.s`
Tests `.insn` usage for function vs object symbols across standard MIPS and microMIPS. Important symbols are `foo`, `bar`, and object `baz`; integration role is section/ISA-mode encoding for raw instruction words and symbol typing.

## `sources/binutils-gdb/gas/testsuite/gas/mips/isa-override-1.s`
Tests nested `.set push/.set pop` with `.set mips3` and `.set mips0`, using instructions/pseudos that require higher ISA support (`ld`, `dli`, `l.d`, `li.d`). It validates temporary ISA overrides and restoration.

## `sources/binutils-gdb/gas/testsuite/gas/mips/isa-override-2.s`
Simpler override test focused only on `dli`. It isolates whether pseudo acceptance follows temporary ISA changes exactly.

## `sources/binutils-gdb/gas/testsuite/gas/mips/itbl.s`
Custom instruction-table test meant to be assembled with `--itbl`, using synthetic mnemonics like `fee`, `fie`, `foh`, and a custom coprocessor register `$d1`. Integration role is external instruction-table loading rather than built-in GAS opcode sets.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-mask-1.s`
Absolute jump target masking test for `j/jal` with various aligned constants. It likely checks how GAS masks/validates high address bits in classic MIPS jump encoding.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-mask-2.s`
Similar jump-mask test but including misaligned constants and `jals` short forms. The visible immediates probe low-bit alignment rules and ISA-specific masking.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-newabi.s`
NewABI `jal` macro test around a local label plus a `dli`. It is a small call-macro regression for 64-bit/new-ABI code generation.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-range.s`
Negative/range test for `jal` to misaligned or out-of-range absolute constants. It is meant to exercise assembler diagnostics or canonicalization rules.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-svr4pic-local-newabi.s`
SVR4 PIC local-call test in new ABI form using `.cpsetup`, `.cpreturn`, and 64-bit save/restore (`sd/ld`). It verifies local `jal bar` lowering and PIC frame metadata for new ABI code.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-svr4pic-local.s`
Older SVR4 PIC local-call test using `.cpload`, `.cprestore`, 32-bit stack frame ops, and `jal bar`. Integration role is classic PIC call-sequence macro emission.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-svr4pic-noreorder.s`
SVR4 PIC call/jump macro test under persistent `.set noreorder`, including weak and external targets. It checks that GAS emits correct call sequences without relying on reordering to fill slots.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal-svr4pic.s`
Same PIC call/jump macro coverage under normal reordered mode. Comparing this with the `noreorder` variant helps isolate scheduler effects on call macros.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jal.s`
Baseline `jal`/`j` macro test for register, local-symbol, and external-symbol targets. It is a core sanity file for jump-and-link pseudo lowering.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalr.s`
Operand-validation test for `jalr` and `jalr.hb`, including deliberately invalid register numbers like `$32` and unusual link/target combinations. This file is mostly about parser acceptance/diagnostics.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalr2.s`
Call relocation test where `jal` targets local/global symbols with addends (`+12`) inside a function with `.cprestore`. It checks how GAS handles nonzero call addends for local and external-like symbols.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalr3.s`
Explicit relocation test using `.reloc ..., R_MIPS_JALR, $bar` attached to `jalr` and `jr`. Important symbols are the reloc labels `1:` and absolute-symbol alias `$bar`; integration role is direct relocation directive support.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalr4.s`
Broader `R_MIPS_JALR` relocation test against three target symbols (`bar0`, `bar1`, `bar2`) with different alignment/ISA-mode properties, including MIPS16. It is a strong integration test for how `jalr/jr` relocations interact with symbol ISA mode and address layout.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalx-addend.s`
Cross-ISA absolute-call/addend test for `jal`/`jalx` between microMIPS `foo` and non-microMIPS `bar`, using very large negative addends. It validates interworking relocation math, not control-flow correctness.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalx-imm.s`
Immediate-form cross-ISA call test using absolute constants for `jal` and `jalx` in both microMIPS and non-microMIPS code. It probes assembler validation of target alignment and ISA-mode switching via immediate calls.

## `sources/binutils-gdb/gas/testsuite/gas/mips/jalx-local.s`
Local cross-ISA call test using both `jal` and `jalx` between microMIPS and non-microMIPS local functions. It is a compact interworking call regression.

## `sources/binutils-gdb/gas/testsuite/gas/mips/l_d-reloc.s`
Relocation and offset-range test for the `l.d` macro/pseudo, including bare offsets, large offsets, `%lo/%hi/%gp_rel`, constants, and addended symbol forms. Integration role is macro lowering plus relocation acceptance for FP double loads.

## `sources/binutils-gdb/gas/testsuite/gas/mips/la-reloc.s`
Smaller relocation-syntax test for `la`, covering `%lo/%hi`, constants, base registers, and symbol+addend cases. Useful as a compact parser reference for `la` relocation operands.

## `sources/binutils-gdb/gas/testsuite/gas/mips/la-warn.s`
Single `la $2, foo` warning/diagnostic trigger. Like `dla-warn.s`, the source is trivial and the harness likely checks a warning rather than object bytes.

## `sources/binutils-gdb/gas/testsuite/gas/mips/la.s`
Huge `la` macro-expansion matrix over constants, offsets, base-register forms, local/external/common symbols, and addends. It is a canonical study file for when GAS chooses GP-relative, absolute, or multi-instruction address materialization.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lb-pic.s`
PIC-oriented `lb` macro test against local/external/common symbols and base-register variants, without the larger addend matrix of `lb.s`. It focuses on how PIC mode changes load-address materialization for byte loads.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lb.s`
Large load-macro matrix for `lb` and sanity checks for sibling load pseudos (`lbu`, `lh`, `lw`, `lwc*`, etc.). It is the load-side analogue of `la.s`, testing address materialization and relocation selection across many symbol classes and addends.

## `sources/binutils-gdb/gas/testsuite/gas/mips/lca.s`
Large matrix for the `lca` macro, paralleling `la.s` but for cached-address or architecture-specific load-address behavior. Its value is in comparing macro lowering choices against the same symbol/addend scenarios used for `la`.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-pic.s`
PIC-mode 64-bit load-macro test for `ld`, limited to local/external/common symbols and small addends. It verifies that PIC address materialization for 64-bit loads follows the expected relocations.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-reloc.s`
64-bit load relocation syntax/range test for `ld`, including `%lo/%hi/%gp_rel`, large offsets, and both `$4` and `$5` bases. It combines direct-encoding boundary checks with relocation-operator acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero-2.s`
Checks load-to-zero-register handling for `ll $0,...`. Integration role is assembler/disassembler correctness for architecturally odd but encodable destination register zero.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero-3.s`
Extends zero-destination load coverage to `lwu`, `ld`, and `lld`. These are edge-case encodings rather than meaningful runtime code.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero-q.s`
Single `lq $0,...` zero-destination test. It likely exists because quadword load decoding may have separate constraints.

## `sources/binutils-gdb/gas/testsuite/gas/mips/ld-zero-u.s`
Zero-destination coverage for paired/unaligned load forms `lwp` and `ldp`. Again, the point is encoding acceptance and disassembly, not semantics.
