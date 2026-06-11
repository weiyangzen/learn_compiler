## `sources/llvm-project/llvm/test/MC/X86/XOP-64.s`
- Purpose: very large 64-bit encoder regression for AMD XOP-family instructions. It exercises scalar/vector forms like `vfrcz*`, `vpcmov`, `vpcomlt*`, `vpermil2*`, `vphadd*`/`vphsub*`, `vpmacs*`, `vpperm`, `vprot*`, `vpsha*`, and `vpshl*`.
- Important coverage: register-only, memory, absolute-displacement, indexed-address, positive/negative displacement, XMM/YMM width, and high-register encodings (`%xmm15`, `%ymm9`). The file is mostly checking exact opcode/VEX-XOP/ModRM/SIB bytes, not execution semantics.
- Integration role: protects `llvm-mc`’s X86 parser/encoder for legacy XOP encodings on `x86_64-unknown-unknown`, with `FileCheck` as the oracle.
- Risks/study notes: extremely repetitive and monolithic, so it is good at catching byte regressions but hard to maintain; there is a visibly truncated `CHECK` line near the first `vpmacsdd -64(%rdx,%rax,4)` case, which is a maintenance hazard.

## `sources/llvm-project/llvm/test/MC/X86/XSAVE-32.s`
- Purpose: i386 encoding checks for `xgetbv`, `xsetbv`, `xsave`, and `xrstor`.
- Important symbols/configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; tests absolute, base-only, base+index, and signed displacement memory forms. `xgetbv`/`xsetbv` are registerless fixed opcodes.
- Integration role: validates MC-layer encoding of XSAVE instructions and 32-bit addressing forms.
- Risks/study notes: only positive encoding cases are covered; no invalid operand or feature-gating cases appear.

## `sources/llvm-project/llvm/test/MC/X86/XSAVE-64.s`
- Purpose: 64-bit encoding coverage for `xsave`/`xrstor` plus `xsave64`/`xrstor64` aliases.
- Important symbols/configuration: REX.W-prefixed `xsave64`/`xrstor64`, plain forms without REX.W, and memory forms using `%rdx`, `%rax`, SIB addressing, and absolute disp32.
- Integration role: checks alias spelling and width-sensitive encoding in the 64-bit assembler.
- Risks/study notes: focused on byte identity only; it does not test any architectural XSAVE-state semantics.

## `sources/llvm-project/llvm/test/MC/X86/XSAVEC-32.s`
- Purpose: i386 encoding test for `xsavec`.
- Important symbols/configuration: memory-only operands across absolute, base, and indexed forms under `--show-encoding`.
- Integration role: protects the MC encoder for the XSAVEC opcode variant in 32-bit mode.
- Risks/study notes: minimal surface area; good smoke test, but not exhaustive.

## `sources/llvm-project/llvm/test/MC/X86/XSAVEC-64.s`
- Purpose: 64-bit encoding test for `xsavec` and `xsavec64`.
- Important symbols/configuration: verifies plain vs REX.W alias forms and multiple addressing modes.
- Integration role: checks that 64-bit alias spellings map to the expected opcode prefixing.
- Risks/study notes: no invalid-form coverage; this is a narrow encoding regression file.

## `sources/llvm-project/llvm/test/MC/X86/XSAVEOPT-32.s`
- Purpose: i386 encoding checks for `xsaveopt`.
- Important symbols/configuration: tests absolute, base, and indexed addressing with positive/negative displacements.
- Integration role: validates MC encoding for the optimized XSAVE opcode in 32-bit mode.
- Risks/study notes: purely encoding-oriented and small.

## `sources/llvm-project/llvm/test/MC/X86/XSAVEOPT-64.s`
- Purpose: 64-bit encoding checks for `xsaveopt` and `xsaveopt64`.
- Important symbols/configuration: plain vs REX.W alias spellings and standard `%rdx/%rax` addressing coverage.
- Integration role: ensures 64-bit parser and encoder agree on XSAVEOPT aliases.
- Risks/study notes: no feature enablement or error-path tests.

## `sources/llvm-project/llvm/test/MC/X86/XSAVES-32.s`
- Purpose: i386 encoding checks for supervisor-state save/restore forms `xsaves` and `xrstors`.
- Important symbols/configuration: fixed memory-only operands, absolute/base/indexed address patterns, and signed displacements.
- Integration role: validates MC encoding for XSAVES/XRSTORS in 32-bit mode.
- Risks/study notes: concise smoke test, not a semantic test.

## `sources/llvm-project/llvm/test/MC/X86/XSAVES-64.s`
- Purpose: 64-bit encoding checks for `xsaves`, `xrstors`, and their `*64` aliases.
- Important symbols/configuration: REX.W aliasing plus plain forms, with absolute and SIB memory addressing.
- Integration role: guards 64-bit spelling/encoding behavior for supervisor XSAVE instructions.
- Risks/study notes: only positive cases are visible.

## `sources/llvm-project/llvm/test/MC/X86/abs8.s`
- Purpose: relocation test for `@ABS8` expressions in object output, not just raw instruction bytes.
- Important symbols/configuration: `foo@ABS8`, `(3+$foo)@ABS8`, and `($foo-4)@ABS8`; checks `R_386_8`, `R_X86_64_8`, and related `R_X86_64_32` relocations via `llvm-objdump -r`.
- Integration role: covers assembler expression lowering plus object-writer relocation selection on both i686 and x86_64 Linux triples.
- Risks/study notes: platform-specific relocation spelling is part of the contract here.

## `sources/llvm-project/llvm/test/MC/X86/addr16-32.s`
- Purpose: verifies address-size overrides on string I/O instructions across `.code64` and `.code32`.
- Important symbols/configuration: `insl`, `gs outsl`, `addr32`, `addr16`, and mode switches; expected disassembly checks `67` and `65` prefixes.
- Integration role: tests mode-sensitive parser/encoder behavior and the disassembler’s interpretation of address-size prefixes.
- Risks/study notes: useful for studying how the same textual instruction maps differently depending on active code mode.

## `sources/llvm-project/llvm/test/MC/X86/address-size.s`
- Purpose: direct byte-encoding test for address-size and operand-size overrides across `.code64`, `.code32`, and `.code16`.
- Important symbols/configuration: 16-bit addressing forms like `(%si)`, `(%bp,%di,1)`, `(%bx,%si,1)` and 64-bit/32-bit override cases; checks exact `0x67` and `0x66` usage.
- Integration role: stresses the assembler’s address-decoder/encoder matrix rather than the disassembler.
- Risks/study notes: concise reference for how LLVM encodes mixed mode/address-size cases.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-32bit.s`
- Purpose: smoke test that automatic branch alignment works in 32-bit mode.
- Important symbols/configuration: `--x86-align-branch-boundary=32 --x86-align-branch=jmp`; `31` `int3` bytes set the `jmp` up against a boundary.
- Integration role: exercises the assembler layout/padding pass outside 64-bit mode.
- Risks/study notes: minimal coverage, but it isolates the mode dependency cleanly.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-align.s`
- Purpose: corner-case test for interaction between `.p2align` and branch-alignment logic.
- Important symbols/configuration: `--x86-align-branch=fused+jcc+call`; checks that a fused `cmp`/`jne` pair remains sane and that a preceding align directive does not break `call` placement.
- Integration role: validates that explicit alignment directives and automatic branch padding compose correctly.
- Risks/study notes: exact NOP placement is part of the regression surface.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-basic.s`
- Purpose: primary functional suite for branch-alignment behavior across `call`, `jmp`, indirect `jmp`, `ret`, relaxable far `jmp`, and `jcc`.
- Important symbols/configuration: repeated `.p2align 5` blocks with carefully chosen `int3` counts; comments explain branch-size arithmetic and negative interaction cases.
- Integration role: this is the core MC-layout regression coverage for branch-boundary padding.
- Risks/study notes: very offset-sensitive; any encoding-size change can cascade through many checks.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-boundary-default.s`
- Purpose: proves the textual assembler does not implicitly enable branch autopadding just because `-mcpu=skylake` is selected.
- Important symbols/configuration: checks there is no inserted NOP before `je`; the RUN line omits explicit alignment flags.
- Integration role: this is mostly policy coverage for default option behavior.
- Risks/study notes: it documents a deliberate limitation called out in the file comments.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-convergence.s`
- Purpose: regression for convergence behavior of the branch-alignment relaxation/layout pass.
- Important symbols/configuration: `REQUIRES: asserts`, `--stats`, and expectation of exactly `3` layout/relaxation steps; also verifies final aligned addresses.
- Integration role: performance and algorithmic-stability test for the assembler, not just a byte test.
- Risks/study notes: stats-count assertions are brittle if the pass structure changes.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-enhanced-relaxation.s`
- Purpose: tests alignment by lengthening earlier unrelaxable instructions with prefixes, not just by inserting NOPs.
- Important symbols/configuration: `-x86-pad-max-prefix-size=1`; compares ordinary alignment behavior against `--mc-relax-all`; uses explicit prefixes like `DS`.
- Integration role: covers the “prefix padding” branch of the layout algorithm.
- Risks/study notes: corner cases are semantic-safety driven; padding cannot be inserted arbitrarily around prefixes.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-fused.s`
- Purpose: tests branch alignment for macro-fused instruction pairs.
- Important symbols/configuration: split into `foo.s` and `bar.s` via `split-file`; `cmp`/`jne` should align as a fused pair, while `cmp`/`jo` should not be treated as fused.
- Integration role: validates fusion-aware branch alignment and NOP insertion behavior.
- Risks/study notes: fusion policy is encoded in the assembler pass, so these checks are intentionally policy-sensitive.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-general.s`
- Purpose: equivalence check between the shorthand option `--x86-branches-within-32B-boundaries` and the explicit flag pair.
- Important symbols/configuration: bytewise object comparison with `cmp %t1 %t2`.
- Integration role: tests option parsing/config normalization rather than individual instruction encoding.
- Risks/study notes: simple but important, because it locks the shorthand’s exact meaning.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-hardcode.s`
- Purpose: verifies the assembler avoids inserting padding between raw hardcoded bytes and following branches/calls.
- Important symbols/configuration: `.byte 0x2e` before `jmp`, `.byte 0x66` before a TLS-style `call`.
- Integration role: protects semantic safety in the presence of user-injected raw prefix bytes.
- Risks/study notes: hardcoded bytes are opaque to higher-level logic, so this is a high-risk area for unsafe rewrites.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-mixed.s`
- Purpose: tests mixed alignment classes in one layout so earlier padding changes later decisions.
- Important symbols/configuration: `--x86-align-branch=jcc+jmp+indirect+call+ret`; comments explain why the second branch’s placement depends on the first branch’s padding.
- Integration role: catches cross-site interactions in the branch-alignment pass.
- Risks/study notes: good study file for second-order layout effects.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-necessary.s`
- Purpose: proves the assembler does not add padding when a target instruction already lies safely within a boundary.
- Important symbols/configuration: covers `js`, `jmp`, indirect `jmp`, `call`, `ret`, and a fused `cmp`/`je` case.
- Integration role: negative baseline for the alignment pass, guarding against over-padding.
- Risks/study notes: complements the positive alignment files well.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-negative.s`
- Purpose: captures currently incorrect but known behavior around labels/fault addresses and automatic padding.
- Important symbols/configuration: label placed immediately before `callq` and before faulting `cmpq (%rsi), %rdi`; checks show padding inserted ahead of the labeled address.
- Integration role: documents a known MC limitation and keeps its current behavior stable until a better control mechanism exists.
- Risks/study notes: this file intentionally codifies undesirable behavior.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-pad-max-prefix.s`
- Purpose: verifies prefix-padding budget does not cause the assembler to make a branch itself misaligned.
- Important symbols/configuration: `-x86-pad-max-prefix-size=5`; a `jmp` remains at `0x18`, and remaining space is filled with NOPs.
- Integration role: tests the heuristic that chooses between branch growth and NOP insertion.
- Risks/study notes: subtle policy file; it constrains optimization, not just correctness.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-prefix.s`
- Purpose: checks alignment safety when explicit instruction prefixes are present.
- Important symbols/configuration: `CS`, `GS`, `data16`, `lock`, `rex64`, and `xacquire` prefix forms before `jmp`/`call`.
- Integration role: ensures automatic padding does not split a prefix from the instruction it prefixes.
- Risks/study notes: some prefixes are unusual on these instructions; the test is about assembler preservation, not CPU usefulness.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-relax-all.s`
- Purpose: tests branch alignment with `--mc-relax-all`, including a configuration with extra prefix-padding budget.
- Important symbols/configuration: short and relaxed `jne` placements, plus fused `testb`/`jne` alignment cases.
- Integration role: covers interaction between “relax everything” mode and boundary padding.
- Risks/study notes: exact layout is sensitive because relaxation changes instruction size globally.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-section-size.s`
- Purpose: verifies section alignment metadata is raised only for sections that contain alignable instructions.
- Important symbols/configuration: `llvm-readobj -S`; `text1` becomes `AddressAlignment: 32`, while other sections remain `1`.
- Integration role: object-writer side effect of branch-alignment policy.
- Risks/study notes: section alignment policy is easy to miss if only disassembly is tested.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-section-type.s`
- Purpose: checks that automatic padding/alignment is limited to executable text sections.
- Important symbols/configuration: `.section text, "ax"`, `.section excluded, "e"`, `.section tls, "awT"`.
- Integration role: validates section-flag gating inside the branch-alignment machinery.
- Risks/study notes: important safeguard against mutating non-text or TLS sections.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-single.s`
- Purpose: matrix test where only one branch class is enabled at a time.
- Important symbols/configuration: five RUN lines for `jcc`, `jmp`, `indirect`, `call`, and `ret`; shared body and different check prefixes show which sites move under each policy.
- Integration role: concise option-semantics regression for the branch-alignment flags.
- Risks/study notes: very dense and useful as a reference for per-kind behavior.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-system.s`
- Purpose: tests semantic-safety exclusions for instructions with one-instruction interrupt-shadow behavior.
- Important symbols/configuration: `sti`, `mov %rax,%ss`, `mov %esi,%ss`, `movw %si,%ss`, and memory loads into `%ss`, all followed by `jmp`.
- Integration role: ensures padding is not inserted between these system instructions and the following branch.
- Risks/study notes: ISA-specific safety rule; without this file, a purely layout-driven pass could be wrong.

## `sources/llvm-project/llvm/test/MC/X86/align-branch-variant-symbol.s`
- Purpose: verifies alignment logic does not pad in front of instructions whose operands are linker-rewritten variant symbols.
- Important symbols/configuration: `@PLT`, `@GOT`, and `@tlscall` forms on `call` and `jmp`; dual x86_64/i386 checks.
- Integration role: protects cooperation between assembler layout and linker/TLS relocation rewriting.
- Risks/study notes: these are especially fragile because the linker may change instruction shape later.

## `sources/llvm-project/llvm/test/MC/X86/align-via-padding-corner.s`
- Purpose: low-level byte test for prefix-padding corner cases with `-x86-pad-for-align=1`.
- Important symbols/configuration: repeated `0x2e` prefixes added before a `jmp`, but no padding inserted illegally after a standalone `DS` prefix or raw `.byte 0x3e`.
- Integration role: directly validates prefix-padding legality rules in emitted bytes.
- Risks/study notes: compact but very implementation-specific.

## `sources/llvm-project/llvm/test/MC/X86/align-via-padding.s`
- Purpose: comprehensive test for alignment via both relaxation and prefix padding.
- Important symbols/configuration: `-mcpu=skylake -x86-pad-max-prefix-size=5 -x86-pad-for-align=1`; early block shows short `jmp` promotion plus prefix padding, later loop block shows boundary-friendly loop-header shaping.
- Integration role: exercises the richest path through the layout algorithm, where branch growth and prefix growth both contribute.
- Risks/study notes: the final backward-`jmp` corner case is especially important because extra padding can overflow short-displacement ranges.

## `sources/llvm-project/llvm/test/MC/X86/align-via-relaxation.s`
- Purpose: isolates alignment via instruction relaxation only, with prefix padding disabled.
- Important symbols/configuration: `-x86-pad-max-prefix-size=0`, optional `-x86-pad-for-align=1`; checks short `jmp` promotion, label stability around `bar`, and loop-header alignment.
- Integration role: regression for the relaxation-only branch of the alignment strategy.
- Risks/study notes: useful study file for seeing how relaxation can replace NOP insertion.

## `sources/llvm-project/llvm/test/MC/X86/amx-avx512-att.s`
- Purpose: ATT-syntax encoding coverage for AMX/AVX512 tile-row conversion and movement instructions.
- Important symbols/configuration: `tcvtrowd2ps`, `tcvtrowps2bf16{h,l}`, `tcvtrowps2ph{h,l}`, `tilemovrow`; operands mix `%tmm`, `%zmm`, GPR row selectors, and immediate row indices.
- Integration role: validates new parser/encoder support for tile-row instructions in ATT syntax.
- Risks/study notes: only positive encoding coverage is visible; masking/error cases are absent.

## `sources/llvm-project/llvm/test/MC/X86/amx-avx512-intel.s`
- Purpose: Intel-syntax mirror of the AMX/AVX512 tile-row encoding tests.
- Important symbols/configuration: same instruction family as the ATT file, using `-x86-asm-syntax=intel -output-asm-variant=1`.
- Integration role: ensures both syntax front ends reach the same EVEX encodings.
- Risks/study notes: good parity check, but coverage gaps match the ATT version.

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-att.s`
- Purpose: broad ATT-syntax APX `adc` encoder suite for x86_64.
- Important symbols/configuration: `{evex}` forced EVEX forms, new three-operand APX forms, byte/word/dword/qword widths, register and memory destinations, immediates of multiple sizes, and a `not llvm-mc` i386 negative run with a fixed error count.
- Integration role: stresses APX parsing, EVEX encoding, high-register handling, and memory-form lowering in the MC layer.
- Risks/study notes: the fixed `ERROR-COUNT-52` makes the negative test brittle; semantics are not tested, only encoding acceptance/rejection.

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-intel.s`
- Purpose: Intel-syntax mirror of the APX `adc` coverage.
- Important symbols/configuration: same EVEX and three-operand forms, with Intel operand order and explicit memory-size keywords.
- Integration role: syntax-parity coverage for the APX `adc` frontend.
- Risks/study notes: largely duplicates ATT coverage by design; still valuable because syntax bugs often diverge.

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-reloc.s`
- Purpose: relocation-selection test for APX `adc` instructions with symbolic immediates.
- Important symbols/configuration: checks `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` based on operand width/signedness, across plain and memory forms.
- Integration role: covers object-writer behavior for newly supported APX encodings, not just the assembler parser.
- Risks/study notes: ELF/x86_64 specific; useful for spotting width/sign-extension mismatches.

## `sources/llvm-project/llvm/test/MC/X86/apx/add-att.s`
- Purpose: very broad ATT-syntax APX `add` suite, including the `{nf}` no-flags decorator.
- Important symbols/configuration: `{evex}`, `{nf}`, three-operand APX forms, register/memory/immediate permutations across all widths, plus i386 rejection with `ERROR-COUNT-104`.
- Integration role: major regression surface for APX syntax, EVEX encoding, and the extra no-flags encoding bit.
- Risks/study notes: huge and byte-sensitive; the negative error-count check is fragile, and the file verifies encoding only, not flag behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/add-intel.s`
- Purpose: Intel-syntax mirror of the APX `add` suite, including `{nf}` forms.
- Important symbols/configuration: Intel operand order, explicit memory-size spellings, EVEX/no-flags decorators, and three-operand APX destinations.
- Integration role: locks syntax parity for APX `add` between Intel and ATT assembly parsers.
- Risks/study notes: like the ATT file, this is exhaustive on encoding shapes but not on runtime semantics.
