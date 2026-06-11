## `sources/llvm-project/llvm/test/MC/X86/apx/imulzu-att.s`
Purpose: validates APX `imulzu{w,l,q}` AT&T parsing and exact EVEX bytes for reg/reg and mem/reg forms, with both short-immediate (`0x6b`) and full-immediate (`0x69`) encodings. Important config is `llvm-mc -triple x86_64 -show-encoding` plus `not ... -triple i386` with `ERROR-COUNT-12`; it integrates as a 64-bit-only assembler regression for extended regs/addressing, but coverage is narrow to positive encodings and diagnostic count.

## `sources/llvm-project/llvm/test/MC/X86/apx/imulzu-intel.s`
Intel-syntax mirror of the `imulzu` coverage, using `-x86-asm-syntax=intel -output-asm-variant=1` to check canonical printed form `imulzu dst, src, imm`. It is mainly a syntax-normalization companion to the AT&T test; risk is that it checks bytes and printing, but not rejection paths or relocations.

## `sources/llvm-project/llvm/test/MC/X86/apx/inc-att.s`
Covers APX `inc` in AT&T syntax across `{evex}`, `{nf}`, unary historical forms, and explicit-destination APX forms for reg and memory operands in all scalar sizes. The key symbols are `{evex}`, `{nf}`, the two-operand APX spelling like `incq %r9, %r9`, and `ERROR-COUNT-32`; this is a strong regression for unary-op expansion, but brittle because every byte and the i386 error count are locked.

## `sources/llvm-project/llvm/test/MC/X86/apx/inc-intel.s`
Intel-syntax equivalent of `inc-att.s`, checking destination-first formatting and explicit size keywords for memory operands. Its integration role is syntax parity for the same EVEX/NF/APX forms; risk is similar brittleness with no extra semantic coverage beyond formatting.

## `sources/llvm-project/llvm/test/MC/X86/apx/invpcid-att.s`
Small AT&T test for APX/EVEX `invpcid`, covering one explicit `{evex}` case and one extended-register case using `r19`, `r28`, and `r29`. It depends on `llvm-mc` 64-bit mode and `ERROR-COUNT-2` for i386 rejection; useful as a targeted encoder sanity check, but it covers only two positive encodings.

## `sources/llvm-project/llvm/test/MC/X86/apx/invpcid-intel.s`
Intel-syntax mirror of the `invpcid` coverage, spelling the memory operand as `xmmword ptr [...]` and keeping the same bytes. This mainly verifies printed Intel syntax for APX extended registers; risk is very limited case breadth.

## `sources/llvm-project/llvm/test/MC/X86/apx/jmpabs-att.s`
Verifies `jmpabs` immediate encoding in AT&T syntax using two 64-bit constants and the APX/REX2-like `0xd5` prefix space, with i386 rejection. It integrates as a direct binary-encoding guard for absolute-immediate jump support; risk is that it does not cover relocations, sign edge cases, or symbol operands.

## `sources/llvm-project/llvm/test/MC/X86/apx/jmpabs-intel.s`
Intel-syntax companion for `jmpabs`, checking the same bytes with bare numeric immediates. Its role is strictly syntax parity and output normalization; coverage remains minimal.

## `sources/llvm-project/llvm/test/MC/X86/apx/kmov-att.s`
Exercises `kmov{b,w,d,q}` in AT&T syntax across k-reg↔k-reg, mem↔k, k↔extended GPR, and APX extended-address forms, with an explicit split between `{evex}`-forced legacy forms and later non-`{evex}` APX forms via `CHECK-NOT: {evex}`. Important details are the size-specific mnemonics, `r16/r17` addressing, and `ERROR-COUNT-24`; this is a good mask-move regression, but printing/encoding checks dominate and semantic breadth is limited.

## `sources/llvm-project/llvm/test/MC/X86/apx/kmov-intel.s`
Intel-syntax mirror of `kmov-att.s`, using explicit memory sizes and destination-first operand order. Integration role is syntax normalization for the same mask/GPR/APX matrix; the `CHECK-NOT` split is still important because it asserts where `{evex}` should stop appearing.

## `sources/llvm-project/llvm/test/MC/X86/apx/long-instruction-err.s`
Negative-only test ensuring the assembler rejects instructions whose encoded length exceeds 15 bytes, including APX forms with segment overrides, address-size interactions, `{nf}`, and `{evex}`. It depends on exact diagnostic text and line references, so it is high-value for encoder guardrails but brittle to wording changes.

## `sources/llvm-project/llvm/test/MC/X86/apx/lzcnt-att.s`
Checks EVEX and `{nf}` encodings for `lzcnt{w,l,q}` in AT&T syntax over reg-reg and mem-reg forms with extended registers. It integrates as a focused encoder regression for APX-prefixed bit-count instructions; risk is no legacy/non-APX comparison and no rejection coverage.

## `sources/llvm-project/llvm/test/MC/X86/apx/lzcnt-intel.s`
Intel-syntax version of the `lzcnt` coverage, validating canonical `lzcnt dst, src` printing and size-qualified memory operands. Its study value is mostly operand-order comparison against the AT&T file.

## `sources/llvm-project/llvm/test/MC/X86/apx/movbe-att.s`
Broad AT&T test for `movbe{w,l,q}` across reg↔reg, reg→mem, and mem→reg, with explicit `{evex}` low-register cases plus APX extended-register/address cases and i386 rejection. It is a solid integration test for operand-direction encoding and extended addressing, but it still only covers positive encoding paths.

## `sources/llvm-project/llvm/test/MC/X86/apx/movbe-intel.s`
Intel-syntax mirror of `movbe-att.s`, using explicit memory sizes and destination-first formatting. This is mainly the printing half of the same encoder regression.

## `sources/llvm-project/llvm/test/MC/X86/apx/movdir64b-att.s`
Tests `movdir64b` with both 32-bit addressed memory (`0x67` prefix) and 64-bit addressed memory, plus APX extended registers, and rejects i386. It integrates as a compact address-size and extended-register regression; risk is only four positive cases and no diagnostic specificity beyond count.

## `sources/llvm-project/llvm/test/MC/X86/apx/movdir64b-intel.s`
Intel-syntax companion for `movdir64b`, spelling the source as `zmmword ptr [...]` while checking the same bytes. Its study value is mainly how size information is surfaced in Intel syntax.

## `sources/llvm-project/llvm/test/MC/X86/apx/movdiri-att.s`
AT&T test for `movdiri` store-like forms with 32-bit and 64-bit source regs, both standard and APX-extended, plus i386 rejection. It is a targeted regression for address-size and operand-width selection, but coverage is intentionally small.

## `sources/llvm-project/llvm/test/MC/X86/apx/movdiri-intel.s`
Intel-syntax mirror of `movdiri-att.s`, with explicit destination memory sizes (`dword ptr`/`qword ptr`). It mainly verifies canonical Intel printing for the same encoder cases.

## `sources/llvm-project/llvm/test/MC/X86/apx/msrimm-att.s`
Covers immediate-MS R forms `rdmsr` and `wrmsrns` in AT&T syntax with `{evex}` and APX extended registers, under 64-bit-only mode. Important details are mixed `#`/`//` comments, operand-order differences, and `ERROR-COUNT-4`; risk is limited immediates and no alternate widths.

## `sources/llvm-project/llvm/test/MC/X86/apx/msrimm-intel.s`
Intel-syntax partner for the MSR-immediate test, checking canonical `rdmsr rN, imm` and `wrmsrns imm, rN` printing. Its role is syntax parity for the same APX encoder surface.

## `sources/llvm-project/llvm/test/MC/X86/apx/mul-att.s`
AT&T regression for unary `mul{b,w,l,q}` under `{evex}` and `{nf}`, covering reg and memory operands with extended-address examples and i386 rejection. It is useful for historically unary ops under APX prefixes, but it does not explore APX explicit-destination spellings.

## `sources/llvm-project/llvm/test/MC/X86/apx/mul-intel.s`
Intel-syntax mirror of the unary `mul` coverage, adding explicit memory sizes and normalized printing. It is largely a formatting companion to the AT&T bytes test.

## `sources/llvm-project/llvm/test/MC/X86/apx/neg-att.s`
Large AT&T matrix for `neg` across `{evex}`, `{nf}`, unary legacy spellings, and APX explicit-destination forms over reg and memory operands in all scalar sizes. Integration role is strong because it exercises unary-op expansion plus ModRM group `/3`; risk is maintenance brittleness due to the wide exact-byte matrix.

## `sources/llvm-project/llvm/test/MC/X86/apx/neg-intel.s`
Intel-syntax mirror of `neg-att.s`, useful mainly for mapping destination-first Intel spellings to the same APX encodings. Coverage and brittleness are otherwise the same.

## `sources/llvm-project/llvm/test/MC/X86/apx/not-att.s`
AT&T test for `not` over unary EVEX and APX explicit-destination forms on reg and memory operands, with i386 rejection but no `{nf}` cases. It is a focused ModRM group `/2` regression; study note is that it parallels `neg` but with a smaller feature surface.

## `sources/llvm-project/llvm/test/MC/X86/apx/not-intel.s`
Intel-syntax equivalent of the `not` coverage, validating destination-first formatting and memory size keywords. It is primarily a syntax-parity test.

## `sources/llvm-project/llvm/test/MC/X86/apx/or-att.s`
Very broad AT&T matrix for `or` covering immediate small/full encodings, reg/mem and mem/reg directions, `{evex}` and `{nf}`, and APX 3-operand destination forms across byte/word/dword/qword sizes. This is one of the most important files in the subset because it hits opcode families `0x80/0x83/0x81/0x08/0x09/0x0a/0x0b`, extended regs, and disp32 addressing; risk is high brittleness from `ERROR-COUNT-104` and many exact-byte assertions.

## `sources/llvm-project/llvm/test/MC/X86/apx/or-intel.s`
Intel-syntax mirror of the huge `or` matrix, with explicit size keywords and canonical destination-first output. It is especially useful for studying APX operand-order normalization between AT&T and Intel, but shares the same maintenance cost.

## `sources/llvm-project/llvm/test/MC/X86/apx/or-reloc.s`
Object-file relocation test for APX `or` immediates, using `llvm-readobj -r` to assert relocation width selection (`R_X86_64_8`, `16`, `32`, `32S`) across `{evex}`, `{nf}`, and APX 3-operand/memory variants. This is the only file here that directly checks assembler-to-object integration rather than raw bytes; risk is that it only checks relocation kinds, not encoded offsets or addends.

## `sources/llvm-project/llvm/test/MC/X86/apx/popcnt-att.s`
Focused AT&T test for `popcnt{w,l,q}` under `{evex}` and `{nf}`, covering reg-reg and mem-reg forms with extended registers. It integrates as a clean APX encoder regression for bit-count instructions, though it has no rejection or canonicalization cases.

## `sources/llvm-project/llvm/test/MC/X86/apx/popcnt-intel.s`
Intel-syntax mirror of the `popcnt` coverage, confirming normalized destination-first printing and explicit memory sizes. Its main study role is syntax comparison.

## `sources/llvm-project/llvm/test/MC/X86/apx/pseudo-rex2.s`
Verifies that the pseudo-prefix `{rex2}` requests actual REX2 emission on otherwise standard instructions, including a mandatory-prefix case for `popcnt`. Study note: the printed assembly drops the pseudo and shows normal mnemonics, so this file is specifically about prefix-selection behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/push2-pop2-att.s`
Tests dual-register stack ops `push2`/`pop2` over a ladder of register pairs from legacy regs through `r31`, checking exact EVEX encodings and operand ordering in AT&T syntax. It is a compact but valuable APX-specific instruction-family regression; risk is no negative-path coverage.

## `sources/llvm-project/llvm/test/MC/X86/apx/push2-pop2-intel.s`
Intel-syntax mirror of `push2-pop2-att.s`, showing the destination-first pair ordering used in printed Intel syntax. It mainly verifies formatting for the same byte patterns.

## `sources/llvm-project/llvm/test/MC/X86/apx/push2p-pop2p-att.s`
Same paired-stack concept as `push2/pop2`, but for the `push2p/pop2p` variant, with different EVEX prefix bytes while keeping the same register-pair progression. Best studied against `push2-pop2-att.s` to isolate prefix-field differences.

## `sources/llvm-project/llvm/test/MC/X86/apx/push2p-pop2p-intel.s`
Intel-syntax companion for `push2p/pop2p`, again mainly useful for comparing printed operand order while preserving the exact byte checks.

## `sources/llvm-project/llvm/test/MC/X86/apx/pushp-popp-att.s`
Tests single-register `pushp`/`popp` in AT&T syntax across legacy regs, `r15`, and `r16`, and contrasts APX-prefixed `pushp/popp` with ordinary `pushq/popq` on `r16`; i386 is rejected. This is a concise study file for the `0xd5` prefix space and stack-op differentiation.

## `sources/llvm-project/llvm/test/MC/X86/apx/pushp-popp-intel.s`
Intel-syntax mirror of the `pushp/popp` coverage, keeping the same byte checks but without the extra `pushq/popq` comparison lines from the AT&T file. Its role is syntax parity only.

## `sources/llvm-project/llvm/test/MC/X86/apx/rao-int-att.s`
AT&T regression for the RAO-INT mnemonics `aadd`, `aand`, `aor`, and `axor`, all as memory-destination forms in 32-bit and 64-bit widths, with both explicit `{evex}` and APX extended-register/address cases. It is useful because the instruction family is compact and byte differences isolate EVEX class bits; risk is no rejection or alternate-addressing coverage.

## `sources/llvm-project/llvm/test/MC/X86/apx/rao-int-intel.s`
Intel-syntax partner for the RAO-INT test, using `dword ptr`/`qword ptr` destinations and destination-first ordering. It mainly validates canonical Intel printing for the same opcode space.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcl-att.s`
Large AT&T matrix for `rcl` covering immediate counts, `cl` counts, implicit-one forms, reg/mem operands, unary EVEX forms, and APX explicit-destination forms, with i386 rejection. It is a high-value regression because it spans opcode families `c0/c1/d0/d1/d2/d3` and APX operand-surface expansion; risk is heavy brittleness from exact bytes and `ERROR-COUNT-47`.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcl-encopt.s`
Targeted canonicalization test proving that count `1` is encoded via implicit-one rotate opcodes and printed without an explicit `$1`. It is best read as the encoding-optimization companion to the general `rcl` matrix.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcl-intel.s`
Intel-syntax mirror of the full `rcl` matrix, important mainly for operand-order and memory-size normalization. Coverage breadth matches the AT&T file.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcr-att.s`
Right-rotate-through-carry analogue of `rcl-att.s`, with the same immediate/`cl`/implicit-one matrix across reg/mem/APX forms and i386 rejection. It is best used for comparison against `rcl` to isolate opcode-group `/3` behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcr-encopt.s`
Focused implicit-one optimization test for `rcr`, showing canonical shortening to `d0/d1` encodings and omission of explicit count `1` in pretty-printed output. It is narrow but important for encoder canonicalization.

## `sources/llvm-project/llvm/test/MC/X86/apx/rcr-intel.s`
Intel-syntax mirror of the full `rcr` coverage, with destination-first forms and size-qualified memory operands. It mainly validates syntax parity.

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-bit-att.s`
Concentrated REX2 bitfield test using `lea` and one `imul` to isolate `R`, `X`, `B`, `W`, and `M` effects, including SIB corner cases and the full `r16-r31` range. This is a key binary-tooling file because it maps specific prefix-bit toggles to exact output bytes; risk is that it does not pair with disassembly or diagnostics.

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-bit-intel.s`
Intel-syntax mirror of the REX2 bit-isolation matrix, easier to read if destination-first `lea` syntax is preferred. Its integration role is identical to the AT&T file.

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-format-att.s`
Systematic survey of REX2 behavior across many LLVM encoding-format families (`AddRegFrm`, `MRMSrcReg`, `MRMSrcMem`, `MRMDestMem`, `MRMXmCC`, ModRM group encodings, etc.) using representative instructions like `mov`, `cmovll`, `imul`, `nopl`, `sete`, `inc`, `mul`, and `idiv`. The section labels are themselves important study aids because they correspond to encoder shape classes; risk is extreme brittleness to format-level refactors.

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-format-intel.s`
Intel-syntax mirror of the format-family survey, keeping the same structural coverage with destination-first printed assembly. It is useful when correlating MC output with format-class names without AT&T operand reversal.

## `sources/llvm-project/llvm/test/MC/X86/apx/rol-att.s`
Very broad AT&T test for `rol` across immediate, `cl`, and implicit-one counts; `{evex}` and `{nf}`; reg and memory operands; and APX explicit-destination forms, with i386 rejection. It is a central regression for shift/rotate opcode-group `/0` plus APX operand-surface changes, but carries high maintenance weight from the massive exact-byte matrix.

## `sources/llvm-project/llvm/test/MC/X86/apx/rol-encopt.s`
Canonicalization-focused `rol` file proving count `1` lowers to implicit-one encodings for both `{evex}` and `{nf}`, including APX explicit-destination cases. It is the shortest way to study how the assembler optimizes rotate counts.

## `sources/llvm-project/llvm/test/MC/X86/apx/rol-intel.s`
Intel-syntax mirror of the full `rol` matrix, validating destination-first output, size-qualified memory operands, and the same optimized/unoptimized byte choices. Its main value is syntax parity and operand-order study.

## `sources/llvm-project/llvm/test/MC/X86/apx/ror-att.s`
Right-rotate counterpart to `rol-att.s`, with the same breadth over count forms, EVEX/NF, reg/mem, and APX explicit destinations. Study note: comparing it to `rol-att.s` cleanly isolates opcode-group `/1` byte differences.

## `sources/llvm-project/llvm/test/MC/X86/apx/ror-encopt.s`
Focused canonicalization test for `ror` with count `1`, proving implicit-one opcode selection and pretty-print suppression of the explicit count. It is a narrow optimization regression.

## `sources/llvm-project/llvm/test/MC/X86/apx/ror-intel.s`
Intel-syntax mirror of the complete `ror` matrix, maintaining the same breadth while checking Intel printing conventions. Its role is mainly parity with the AT&T file.

## `sources/llvm-project/llvm/test/MC/X86/apx/sar-att.s`
Large AT&T matrix for arithmetic right shift across immediate, `cl`, and implicit-one counts; `{evex}` and `{nf}`; reg/mem operands; and APX explicit-destination forms, with i386 rejection. It is an important regression for ModRM group `/7` under APX-expanded syntax, but like the rotate tests it is very brittle.

## `sources/llvm-project/llvm/test/MC/X86/apx/sar-encopt.s`
Focused count-`1` optimization test for `sar`, showing implicit-one encoding choice across `{evex}`, `{nf}`, and APX destination forms. This is the canonicalization companion to `sar-att.s`.

## `sources/llvm-project/llvm/test/MC/X86/apx/sar-intel.s`
Intel-syntax version of the full `sar` matrix, checking destination-first output and explicit memory sizes while preserving the same encoding breadth. It mainly serves syntax parity and study of operand order.

## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-att.s`
Large AT&T regression for `sbb` covering immediate short/full forms, reg/mem and mem/reg directions, and APX 3-operand destination forms across all scalar sizes with i386 rejection. It is structurally similar to `or-att.s` but for carry-sensitive arithmetic opcodes (`0x80/0x83/0x81/0x18/0x19/0x1a/0x1b`); risk is high brittleness and, in this subset, there is no Intel twin to cross-check printed syntax.
