## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-intel.s`
- Purpose: APX Intel-syntax assembler test for `sbb`, checking printed mnemonic forms and exact EVEX encodings from `llvm-mc`.
- Important symbols/config: uses `{evex}` for 2-operand destructive forms and APX 3-operand non-destructive forms like `sbb cl, bl, 123`; covers `imm8`, `imm16`, `imm32`, reg-reg, reg-mem, mem-reg, and all scalar widths.
- Dependencies/integration: driven by `llvm-mc -x86-asm-syntax=intel -output-asm-variant=1` and validated by `FileCheck`; this is a backend MC encoding/pretty-print regression test.
- Risks: broad operand matrix means assembler bugs can hide in EVEX prefix fields, width selection, high-register encoding, or Intel operand-order printing; no negative cases here.
- Study notes: `0x80/0x81/0x83` cover immediate forms, `0x18/0x19/0x1a/0x1b` cover register/memory forms; the extra destination register in APX 3-operand cases is the main feature under test.

## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-reloc.s`
- Purpose: verifies relocation types for symbolic immediates in APX `sbb` object emission.
- Important symbols/config: checks `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` across byte/word/dword/qword forms, including memory destinations and APX 3-operand forms.
- Dependencies/integration: `llvm-mc -filetype=obj` feeds `llvm-readobj -r`; integration point is MC object writer relocation selection, not textual encoding.
- Risks: signed-vs-unsigned relocation choice for 64-bit immediates is easy to regress; test does not inspect addends or section offsets.
- Study notes: `sbbq $foo, ...` intentionally expects `R_X86_64_32S`, matching sign-extended imm32 encoding rules.

## `sources/llvm-project/llvm/test/MC/X86/apx/setcc-att.s`
- Purpose: AT&T-syntax APX test for EVEX-encoded `setcc` byte-result instructions.
- Important symbols/config: enumerates all 16 condition codes, both register and memory destinations; also runs a negative `i386` parse with `ERROR-COUNT-32`.
- Dependencies/integration: `llvm-mc -show-encoding` plus `FileCheck`; exercises APX availability gating and opcode selection `0x40`..`0x4f`.
- Risks: condition-code aliasing/printing can drift; the last check expects printed `setgb (%rax)` after assembling `setg`, so this file also relies on canonicalized disassembly spelling.
- Study notes: every encoding keeps the same EVEX prefix shape except the low opcode nibble matching the condition.

## `sources/llvm-project/llvm/test/MC/X86/apx/setcc-intel.s`
- Purpose: Intel-syntax counterpart to the APX `setcc` coverage.
- Important symbols/config: same 16 condition codes, `al` and `byte ptr [rax]` forms, no explicit negative `i386` run here.
- Dependencies/integration: validates Intel parser plus Intel pretty-printer under `-output-asm-variant=1`.
- Risks: mostly formatting/operand rendering regressions rather than semantic ones because only simple byte destinations are exercised.
- Study notes: useful paired read with the AT&T file to separate syntax-layer behavior from opcode behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/setzucc-att.s`
- Purpose: tests APX `setzucc` family in AT&T syntax, including aliases.
- Important symbols/config: covers all 16 `setzu*` conditions for register and memory destinations, plus alias spellings like `setzunae`, `setzuc`, `setzuz`, `setzupe`; expects `ERROR-COUNT-46` on `i386`.
- Dependencies/integration: `llvm-mc` encoding plus canonical output normalization through `FileCheck`.
- Risks: alias canonicalization is the main fragile point; mistakes could still encode correctly but print the wrong normalized mnemonic.
- Study notes: EVEX prefix differs from plain `setcc` in the P2 byte (`...0x18...` vs `...0x08...`), which is the clearest encoding cue here.

## `sources/llvm-project/llvm/test/MC/X86/apx/setzucc-intel.s`
- Purpose: Intel-syntax coverage for `setzucc` and its aliases.
- Important symbols/config: mirrors the AT&T matrix for `al` and `byte ptr [rax]`, then rechecks alias normalization to canonical `setzu*` spellings.
- Dependencies/integration: Intel parser and printer only; no architecture-rejection test in this file.
- Risks: same alias-printing risk as AT&T version, plus Intel memory spelling stability.
- Study notes: this file is primarily about front-end syntax parity, not new opcode space.

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-att.s`
- Purpose: large AT&T-syntax APX test for `shl` encodings, including APX `{nf}` and 3-operand non-destructive forms.
- Important symbols/config: covers imm8 counts, implicit count `1`, `%cl` counts, register-only and memory operands, widths b/w/l/q, `{evex}` destructive forms, `{nf}` flag-suppressed forms, and destination-separate APX forms; `ERROR-COUNT-94` on `i386`.
- Dependencies/integration: `llvm-mc` encoding and feature gating; validates EVEX prefix bits that distinguish normal vs `{nf}` (`...0x08...` vs `...0x0c...`) and 2-op vs 3-op (`...0x18...`/`...0x1c...`).
- Risks: very dense matrix, so missing a single variant can hide; implicit-count optimizations are not covered here, only in `shl-encopt.s`.
- Study notes: opcodes split across `0xc0/0xc1` for imm, `0xd0/0xd1` for implicit 1, and `0xd2/0xd3` for `%cl`.

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-encopt.s`
- Purpose: focused encoding-optimization test ensuring `shl $1,...` uses the short implicit-count encodings.
- Important symbols/config: checks `{evex}`, `{nf}`, APX 3-operand, and memory forms across all widths; verifies output prints without explicit `$1`.
- Dependencies/integration: relies on assembler canonicalization/optimization, not just raw acceptance.
- Risks: if MC stops folding immediate `1` to `D0/D1`, codegen remains functionally correct but ABI-visible bytes change; this test catches that.
- Study notes: compare against `shl-att.s` to see the optimized `d0/d1` choice replacing `c0/c1 + imm8`.

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-intel.s`
- Purpose: Intel-syntax matrix for APX `shl`.
- Important symbols/config: mirrors AT&T coverage for immediates, `cl`, implicit 1, memory/reg destinations, `{evex}`, `{nf}`, and 3-operand APX forms.
- Dependencies/integration: exercises Intel operand order and pretty-printing alongside identical opcode coverage.
- Risks: because Intel syntax places destination first, APX 3-operand printing is easy to mishandle even if AT&T is correct.
- Study notes: useful to verify that destructive 2-op and non-destructive 3-op forms remain distinguishable in Intel syntax.

## `sources/llvm-project/llvm/test/MC/X86/apx/shld-att.s`
- Purpose: AT&T-syntax APX test for double-width left shift `shld`.
- Important symbols/config: covers word/dword/qword, immediate and `%cl` counts, register and memory destinations, `{evex}`, `{nf}`, and APX 4-operand non-destructive forms; rejects `i386` with `ERROR-COUNT-48`.
- Dependencies/integration: MC encoder/decoder for opcodes `0x24` and `0xa5` under EVEX/APX rules.
- Risks: operand ordering is subtle because classic `shld` already has three logical operands; APX adds a separate destination, making printer/parser mistakes plausible.
- Study notes: the 4-operand forms are the distinguishing APX feature here; memory forms preserve source register plus count plus explicit destination register.

## `sources/llvm-project/llvm/test/MC/X86/apx/shld-intel.s`
- Purpose: Intel-syntax version of APX `shld` coverage.
- Important symbols/config: same width/count/addressing matrix as the AT&T file, but rendered as `shld dst, src, count` and `shld dstOut, dstIn, src, count` for APX forms.
- Dependencies/integration: validates Intel parsing of unusually high-arity instructions.
- Risks: high arity plus Intel destination-first order is a likely source of ambiguity bugs.
- Study notes: read together with the AT&T file to understand how LLVM normalizes APX multi-destination shift syntax across assemblers.

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-att.s`
- Purpose: AT&T-syntax APX test for logical right shift `shr`.
- Important symbols/config: same structural matrix as `shl-att.s` but with `shr` opcodes (`/5` group, e.g. `0xeb`, `0xea`, `0xe9` in ModRM); includes `{nf}`, APX 3-operand, memory forms, imm8, `%cl`, and implicit 1; `ERROR-COUNT-94`.
- Dependencies/integration: MC encoding and APX availability checks.
- Risks: because the file is parallel to `shl-att.s`, copy-paste drift is a risk; only exact byte checks guarantee the opcode selector actually changed.
- Study notes: compare against `shl` to isolate the opcode-group change while EVEX APX structure stays constant.

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-encopt.s`
- Purpose: verifies `shr $1,...` short-form encoding optimization.
- Important symbols/config: covers `{evex}`, `{nf}`, 3-operand APX, and memory forms across all widths.
- Dependencies/integration: checks assembler canonicalization from explicit immediate-one syntax to `d0/d1` encodings.
- Risks: same ABI-visible byte regression risk as `shl-encopt.s`.
- Study notes: printed output drops the literal `1`, confirming LLVM’s preferred canonical assembly text.

## `sources/llvm-project/llvm/test/MC/X86/apx/shr-intel.s`
- Purpose: Intel-syntax APX `shr` matrix.
- Important symbols/config: mirrors the AT&T `shr` coverage for immediates, `cl`, implicit-one, `{nf}`, non-destructive destinations, and complex memory addressing.
- Dependencies/integration: Intel parser/pretty-printer validation on top of the same MC encoding surface.
- Risks: same operand-order and high-arity printing risks as Intel `shl`.
- Study notes: if a failure appears only here and not in `shr-att.s`, it is likely syntax-layer rather than encoding-layer.

## `sources/llvm-project/llvm/test/MC/X86/apx/shrd-att.s`
- Purpose: AT&T-syntax APX test for double-width right shift `shrd`.
- Important symbols/config: word/dword/qword, immediate and `%cl` counts, reg/mem destinations, `{evex}`, `{nf}`, and APX 4-operand destination-separate variants; `ERROR-COUNT-48`.
- Dependencies/integration: MC coverage for opcodes `0x2c` and `0xad`.
- Risks: same as `shld`, especially around operand permutation and printer canonicalization.
- Study notes: structurally identical to `shld-att.s` except for opcode family, so differences here are good signals of right-shift-specific bugs.

## `sources/llvm-project/llvm/test/MC/X86/apx/shrd-intel.s`
- Purpose: Intel-syntax coverage for APX `shrd`.
- Important symbols/config: matches the AT&T file’s width/count/memory matrix and APX 4-operand forms.
- Dependencies/integration: stresses Intel parser/printer with multi-operand APX extensions.
- Risks: destination-first Intel syntax can hide source/destination swaps in 4-operand forms if not byte-checked; this file does byte-check them.
- Study notes: together with `shld-intel.s`, this shows the APX policy for multi-operand shift-family syntax.

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-att.s`
- Purpose: broad AT&T-syntax APX test for `sub`, including `{nf}` and non-destructive APX forms.
- Important symbols/config: covers imm8/imm16/imm32, reg-reg, reg-mem, mem-reg, all scalar widths, `{evex}`, `{nf}`, and APX 3-operand forms; rejects `i386` with `ERROR-COUNT-104`.
- Dependencies/integration: `llvm-mc` encoding/printing and APX feature gating; includes relocation-relevant immediate sizes but not symbolic relocations.
- Risks: huge matrix makes omissions easy; correctness depends on EVEX prefix bits, opcode group selection (`0x80/81/83`, `0x28/29/2a/2b`), and no-flags modifier handling.
- Study notes: this is the arithmetic analogue of the shift tests, with `{nf}` toggling flags behavior encoded in EVEX rather than mnemonic changes.

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-intel.s`
- Purpose: Intel-syntax mirror of the APX `sub` test matrix.
- Important symbols/config: same immediate/register/memory coverage as AT&T, with Intel destination-first printing and APX 3-operand forms like `sub r15, r9, 123`.
- Dependencies/integration: validates Intel parsing and text rendering for APX arithmetic extensions.
- Risks: APX 3-operand Intel syntax is particularly easy to misread; exact byte checks prevent silent operand-role swaps.
- Study notes: compare against `sub-att.s` when debugging whether a failure is in opcode selection or syntax lowering.

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-reloc.s`
- Purpose: relocation test for APX `sub` with symbolic immediates, including `{nf}` forms.
- Important symbols/config: checks all immediate relocation widths and sign behavior, across destructive and non-destructive forms, reg and memory destinations.
- Dependencies/integration: object emission path via `llvm-mc -filetype=obj` and `llvm-readobj -r`.
- Risks: `{nf}` should not affect relocation typing; this file ensures relocation logic is operand-size-driven rather than modifier-driven.
- Study notes: useful contrast with `sbb-reloc.s` because it extends the same relocation idea to `{nf}` and richer APX forms.

## `sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-att.s`
- Purpose: AT&T-syntax APX test for `tzcnt` with `{evex}` and `{nf}`.
- Important symbols/config: covers w/l/q register-register and memory-register forms with one complex addressing mode; no negative architecture run.
- Dependencies/integration: checks EVEX encoding of a BMI-style instruction under APX register-extension rules.
- Risks: coverage is narrow: no 3-operand APX form, no relocation, no i386 rejection; mainly guards basic EVEX/NF encoding stability.
- Study notes: the `{nf}` variant only changes the EVEX prefix nibble, not opcode `0xf4` or operand structure.

## `sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-intel.s`
- Purpose: Intel-syntax companion for APX `tzcnt`.
- Important symbols/config: same w/l/q reg-reg and memory-reg coverage, with memory rendered as typed Intel pointers.
- Dependencies/integration: Intel parser/printer verification layered on the same MC opcode checks.
- Risks: limited addressing/operand matrix means it is a smoke test, not exhaustive APX BMI coverage.
- Study notes: notable because memory displacement here is `123`, while some surrounding files use `291`; that shows the exact address pattern is incidental.

## `sources/llvm-project/llvm/test/MC/X86/apx/user-msr-att.s`
- Purpose: AT&T-syntax test for APX user-mode MSR instructions `urdmsr` and `uwrmsr`.
- Important symbols/config: checks immediate-MSR-index forms and register-register forms, including extended APX registers `%r19`/`%r23`; rejects `i386` with `ERROR-COUNT-8`.
- Dependencies/integration: `llvm-mc --show-encoding`; this is specialized opcode coverage for new APX system-style instructions.
- Risks: extended-register numbering beyond legacy GPRs is a key fragility; immediate form encodes a 32-bit literal and could regress in width or operand order.
- Study notes: `urdmsr` and `uwrmsr` share opcode `0xf8` but differ in EVEX prefix contents (`...7f...` vs `...7e...`).

## `sources/llvm-project/llvm/test/MC/X86/apx/user-msr-intel.s`
- Purpose: Intel-syntax version of the APX user-MSR tests.
- Important symbols/config: mirrors the AT&T forms with Intel operand order, again exercising `r19` and `r23`.
- Dependencies/integration: validates Intel syntax handling for instructions with uncommon immediate/register semantics.
- Risks: operand-order confusion is plausible because read and write mnemonics flip intuitive source/destination roles.
- Study notes: the printed syntax makes the semantic asymmetry clearer: `urdmsr dst, imm` versus `uwrmsr imm, src`.

## `sources/llvm-project/llvm/test/MC/X86/apx/vmx-att.s`
- Purpose: AT&T-syntax APX coverage for VMX instructions `invept` and `invvpid`.
- Important symbols/config: tests one form using APX extended registers `%r28/%r29/%r19` without explicit `{evex}`, plus one `{evex}` form using legacy registers; rejects `i386` with `ERROR-COUNT-4`.
- Dependencies/integration: backend MC support for EVEX/APX register extension on VMX instructions and required xmmword memory operand size.
- Risks: these instructions are niche and may be under-tested elsewhere; high-register memory-index encoding is the main regression target.
- Study notes: `invept` and `invvpid` differ only in opcode byte `0xf0` vs `0xf1` in this test.

## `sources/llvm-project/llvm/test/MC/X86/apx/vmx-intel.s`
- Purpose: Intel-syntax companion for APX VMX instruction coverage.
- Important symbols/config: same `invept`/`invvpid` forms, explicitly typed as `xmmword ptr`, with APX high-register addressing and `{evex}` legacy-register examples.
- Dependencies/integration: Intel parser/printer behavior for system instructions with memory-only structured operands.
- Risks: typed memory operand spelling is part of the contract here; wrong size text could hide parser ambiguity.
- Study notes: the non-`{evex}` forms show APX register extension can be implicit from operand choice.

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-att.s`
- Purpose: broad AT&T-syntax APX test for `xor`, including `{nf}` and 3-operand forms.
- Important symbols/config: same matrix style as `sub-att.s`: immediate widths, reg-reg, reg-mem, mem-reg, all scalar widths, `{evex}`, `{nf}`, APX non-destructive destination forms, and `ERROR-COUNT-104` on `i386`.
- Dependencies/integration: MC encoder/pretty-printer coverage for opcodes `0x80/81/83`, `0x30/31/32/33`.
- Risks: exact opcode-group bytes are the main distinction from `sub`; copy-structure means accidental opcode reuse would be a plausible regression.
- Study notes: because `xor` is common in zeroing idioms, byte-stable encoding choices matter beyond pure correctness.

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-intel.s`
- Purpose: Intel-syntax mirror of APX `xor` coverage.
- Important symbols/config: matches the AT&T file’s operand matrix for immediates, registers, memory, `{nf}`, and APX 3-operand forms.
- Dependencies/integration: validates Intel front-end behavior for one of the most heavily used scalar ALU ops under APX.
- Risks: same destination-first ambiguity as other Intel APX arithmetic tests; byte checks mitigate it.
- Study notes: useful reference for how LLVM prints APX non-destructive integer ALU operations in Intel syntax consistently across opcodes.

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-reloc.s`
- Purpose: relocation test for APX `xor` symbolic immediates, including `{nf}` variants.
- Important symbols/config: checks relocation class selection for 8/16/32/32S immediates across reg and memory destinations and APX 3-operand forms.
- Dependencies/integration: object writer relocation behavior via `llvm-readobj -r`.
- Risks: same class-selection hazards as `sub-reloc.s`; `{nf}` must remain relocation-neutral.
- Study notes: this file completes the pattern across APX ALU ops in this subset: plain encoding tests, Intel/AT&T syntax parity, and relocation-specific object tests.
