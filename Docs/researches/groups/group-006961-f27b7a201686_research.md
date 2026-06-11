## `sources/llvm-project/llvm/test/MC/X86/apx/add-reloc.s`
- Purpose: relocation test for APX `add` with symbolic immediates; verifies the object writer chooses relocation width from operand size, not from APX decorators or three-operand form.
- Important details: `llvm-mc -filetype=obj | llvm-readobj -r` feeds `FileCheck`; cases cover `{evex}`, `{nf}`, register destinations, memory destinations, and 8/16/32/64-bit forms mapping to `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and signed `R_X86_64_32S`.
- Integration/risk/study notes: this sits at the MC/ELF relocation boundary, not just parser/encoder coverage; the key edge is `addq $foo` still using a 32-bit signed relocation, and APX syntax variants must not perturb that.

## `sources/llvm-project/llvm/test/MC/X86/apx/adx-att.s`
- Purpose: AT&T-syntax encoding test for APX forms of ADX instructions `adcx*` and `adox*`.
- Important details: runs positive x86_64 assembly and negative i386 assembly with exact `ERROR-COUNT-16`; covers 2-operand and APX 3-operand register/memory forms, including extended registers `%r16`..`%r18`, with exact EVEX byte sequences.
- Integration/risk/study notes: validates parser + encoder acceptance of APX-expanded ADX, especially new destination register encodings and the i386 gating; if operand order or EVEX map bits change, these exact encodings break first.

## `sources/llvm-project/llvm/test/MC/X86/apx/adx-intel.s`
- Purpose: Intel-syntax companion to `adx-att.s`, ensuring the same APX ADX instructions assemble correctly under `-x86-asm-syntax=intel`.
- Important details: checks `adcx`/`adox` register and memory forms, including 3-operand APX forms and explicit `dword ptr`/`qword ptr` typing; output is normalized through `-output-asm-variant=1`.
- Integration/risk/study notes: mostly a syntax-front-end parity test; the main study point is Intel operand order reversal versus AT&T while preserving identical encodings.

## `sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-att.s`
- Purpose: AT&T encoding coverage for APX-enabled AMX tile memory/config instructions.
- Important details: tests `ldtilecfg`, `sttilecfg`, `tileloadd`, `tileloaddt1`, `tilestored`; each has a legacy `{evex}` base-register case and an APX extended-register case using `%r28/%r29` and `%tmm6`; negative i386 run expects `ERROR-COUNT-10`.
- Integration/risk/study notes: this exercises EVEX/APX addressing expansion for AMX instructions, not tile arithmetic; the high-value edge is extended GPR use in memory operands for instructions that historically only needed standard registers.

## `sources/llvm-project/llvm/test/MC/X86/apx/amx-tile-intel.s`
- Purpose: Intel-syntax mirror of the AMX tile APX tests.
- Important details: same instruction set and encodings as AT&T file, but validates Intel memory syntax like `[r28 + 4*r29 + 291]` and operand order for `tileloadd`/`tilestored`.
- Integration/risk/study notes: confirms syntax-layer parity for AMX/APX; useful study contrast with the AT&T file because only spelling/order changes while EVEX bytes stay fixed.

## `sources/llvm-project/llvm/test/MC/X86/apx/and-att.s`
- Purpose: exhaustive AT&T-syntax encoding test for APX `and` forms across immediates, reg-reg, reg-mem, mem-reg, 2-operand legacy-like forms, and APX 3-operand forms.
- Important details: covers `{evex}` and `{nf}` decorators, 8/16/32/64-bit widths, 8-bit and full-width immediates, extended registers, and memory operands with scaled indexed addressing; `ERROR-COUNT-104` guards 32-bit rejection.
- Integration/risk/study notes: this is broad parser/encoder coverage for APX logical ops; the main risks are wrong EVEX pp/map bits for width, incorrect `{nf}` bit placement, or accidental loss of three-operand APX forms.

## `sources/llvm-project/llvm/test/MC/X86/apx/and-intel.s`
- Purpose: Intel-syntax counterpart to the large AT&T `and` test matrix.
- Important details: validates Intel operand order and required size qualifiers (`byte ptr`, `word ptr`, etc.) for the same immediate/register/memory/APX-3-operand space, again with `{evex}` and `{nf}` variants.
- Integration/risk/study notes: important for front-end parity because Intel syntax expresses the APX third operand differently; useful study point is how identical encodings arise from reordered operands.

## `sources/llvm-project/llvm/test/MC/X86/apx/and-reloc.s`
- Purpose: relocation-width test for APX `and` symbolic immediates, analogous to `add-reloc.s`.
- Important details: checks `{evex}`, `{nf}`, 2-operand and 3-operand forms, register and memory destinations, and expected ELF relocations `R_X86_64_8/16/32/32S`.
- Integration/risk/study notes: confirms relocation selection is driven by encoded immediate width for `and`, including APX three-operand spellings; `andq` again deliberately maps to signed 32-bit relocation.

## `sources/llvm-project/llvm/test/MC/X86/apx/andn-att.s`
- Purpose: AT&T encoding test for APX forms of BMI1 `andn`.
- Important details: covers `{nf}` and `{evex}` on classic-width registers plus undecorated APX extended-register cases; includes register and memory inputs, 32/64-bit variants, and i386 rejection with `ERROR-COUNT-12`.
- Integration/risk/study notes: this validates APX decoration support layered onto a BMI instruction with inherent 3-operand semantics; the study point is that extended-register APX forms use undecorated syntax while legacy-width cases explicitly test decorator bits.

## `sources/llvm-project/llvm/test/MC/X86/apx/andn-intel.s`
- Purpose: Intel-syntax version of the APX `andn` coverage.
- Important details: same cases as AT&T, expressed as `andn dst, src1, src2/mem`; explicit `dword ptr` and `qword ptr` typing is required for memory forms.
- Integration/risk/study notes: primarily syntax parity; compare against the AT&T file to understand operand-role mapping for an already-ternary instruction.

## `sources/llvm-project/llvm/test/MC/X86/apx/bextr-att.s`
- Purpose: AT&T encoding coverage for APX `bextr`.
- Important details: tests `{nf}` and `{evex}` decorated classic-register forms plus undecorated extended-register APX forms, with both register and memory second source operands and 32/64-bit widths.
- Integration/risk/study notes: similar structure to `andn`; risk areas are EVEX payload bits and correct assignment of control/input/destination operands in ternary encodings.

## `sources/llvm-project/llvm/test/MC/X86/apx/bextr-intel.s`
- Purpose: Intel-syntax companion for APX `bextr`.
- Important details: validates `bextr dst, src, control` ordering with register and typed memory forms, matching the AT&T encodings exactly.
- Integration/risk/study notes: useful for checking that parser operand reordering feeds the same encoder contracts as the AT&T tests.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsi-att.s`
- Purpose: AT&T encoding test for APX `blsi`.
- Important details: covers `{nf}`/`{evex}` decorated classic register and memory forms and extended-register APX forms for 32/64-bit widths; negative i386 path expects `ERROR-COUNT-12`.
- Integration/risk/study notes: this is unary-source, single-destination BMI coverage with APX register-file expansion; the main edge is memory-source encoding with EVEX/APX addressing.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsi-intel.s`
- Purpose: Intel-syntax mirror of APX `blsi`.
- Important details: same register and typed memory cases, with destination-first Intel ordering.
- Integration/risk/study notes: lightweight syntax parity test; compare with AT&T to see that only surface syntax changes for a unary BMI op.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsmsk-att.s`
- Purpose: AT&T encoding coverage for APX `blsmsk`.
- Important details: same structure as `blsi-att.s`: `{nf}`/`{evex}` decorated classic forms, extended-register APX cases, register/memory sources, and 32/64-bit widths.
- Integration/risk/study notes: part of a family of near-identical BMI unary tests; good study note is that only EVEX opcode payload differs across `blsi`/`blsmsk`/`blsr`.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsmsk-intel.s`
- Purpose: Intel-syntax APX `blsmsk` coverage.
- Important details: destination-first register and typed memory-source forms, matching AT&T bytes exactly.
- Integration/risk/study notes: reinforces syntax parity and isolates parser differences from encoder differences.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsr-att.s`
- Purpose: AT&T encoding test for APX `blsr`.
- Important details: tests decorated classic forms and undecorated extended-register forms over register and memory sources, 32/64-bit widths, with exact EVEX encodings and i386 rejection.
- Integration/risk/study notes: same integration role as other unary BMI APX files; especially useful for regression detection when opcode tables are bulk-edited.

## `sources/llvm-project/llvm/test/MC/X86/apx/blsr-intel.s`
- Purpose: Intel-syntax mirror of APX `blsr`.
- Important details: destination-first register and typed memory-source forms corresponding directly to the AT&T test.
- Integration/risk/study notes: syntax-only coverage; keeps Intel front-end behavior aligned with the shared encoder.

## `sources/llvm-project/llvm/test/MC/X86/apx/bmi2-att.s`
- Purpose: broad AT&T encoding test for APX forms of BMI2 instructions: `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, `shrx`.
- Important details: groups instructions by mnemonic; uses `{evex}` on baseline-register cases and undecorated APX extended-register cases, with register and memory operands, immediate rotation counts for `rorx`, and `ERROR-COUNT-56` for i386 rejection.
- Integration/risk/study notes: this is a major opcode-table regression net for APX BMI2 support; key edges are ternary operand ordering, immediate placement for `rorx`, and distinct EVEX payload bits across closely related shifts/extract/deposit instructions.

## `sources/llvm-project/llvm/test/MC/X86/apx/bmi2-intel.s`
- Purpose: Intel-syntax companion for APX BMI2 instructions.
- Important details: same mnemonic groups and coverage as AT&T, with Intel ordering such as `mulx dst1, dst2, src` and explicit memory size annotations.
- Integration/risk/study notes: high-value for parser parity because BMI2 instructions already have nontrivial operand roles; this catches mismapped Intel operand positions without changing encoder expectations.

## `sources/llvm-project/llvm/test/MC/X86/apx/bzhi-att.s`
- Purpose: AT&T encoding test for APX `bzhi`.
- Important details: includes `{nf}` and `{evex}` decorated classic forms, undecorated extended-register APX forms, register and memory second-source cases, and 32/64-bit widths with exact bytes.
- Integration/risk/study notes: structurally similar to `bextr`/`andn`; the main study point is APX support for BMI2 ternary instructions with both decorator testing and extended-register expansion.

## `sources/llvm-project/llvm/test/MC/X86/apx/bzhi-intel.s`
- Purpose: Intel-syntax APX `bzhi` coverage.
- Important details: validates `bzhi dst, src, index` ordering across register and typed memory forms, plus `{nf}`/`{evex}` decorator handling.
- Integration/risk/study notes: parser-parity companion to the AT&T file; useful when studying how Intel syntax expresses APX ternary BMI2 instructions.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att-error.s`
- Purpose: negative AT&T parser test for APX conditional-compare flag-annotation syntax.
- Important details: intentionally malformed `ccmpeq` lines check specific diagnostics for missing `{`, missing `dfv`, missing `=`, malformed separator handling, invalid flags (`pf`), duplicate flags, and missing closing `}`; line/column accuracy is part of the contract.
- Integration/risk/study notes: this guards the directive-like `{dfv=...}` parser, not instruction encoding; the largest risk is diagnostic drift when parser recovery or tokenization changes.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att.s`
- Purpose: exhaustive AT&T positive test for APX `ccmp*` instructions, covering flag-vector syntax, condition-code families, operand widths, operand kinds, aliases, case insensitivity, and `{evex} cmp*` aliasing.
- Important details: `ERROR-COUNT-466` enforces x86_64-only support; first block verifies `dfv` flag-set encoding and normalization, then a huge matrix covers condition codes (`b`, `f`, `l`, `le`, `ae`, `a`, `ge`, `g`, `no`, `ns`, `ne`, `be`, `o`, `s`, `t`, `e`) over imm/reg/mem and width variants; later blocks verify case-insensitive flag names and aliases like `{evex} cmp* -> ccmpt* {dfv=}` and condition-code synonyms (`ccmpc`, `ccmpnae`, etc.).
- Integration/risk/study notes: this is the central APX CCMP semantic/encoding test. It stresses parser normalization, opcode selection, immediate-width optimization, and alias resolution simultaneously; any table-driven refactor around CCMP will likely fail here first.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-encopt.s`
- Purpose: focused encoding-optimization test for `ccmp{e}` immediate forms.
- Important details: verifies assembler chooses short-immediate opcode `0x83` for `$123` in register and simple memory destinations across word/dword/qword forms with `dfv=` empty.
- Integration/risk/study notes: narrower than `ccmp-att.s`; specifically guards instruction-size optimization so future matching changes do not regress to full-immediate `0x81` encodings.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-intel-error.s`
- Purpose: Intel-syntax negative parser test for APX CCMP flag-vector syntax.
- Important details: mirrors the AT&T error cases with Intel spellings like `ccmpe 1 rbx, rax`; checks precise diagnostics for malformed `{dfv=...}` clauses, invalid flags, duplicates, and missing delimiters.
- Integration/risk/study notes: this isolates Intel parser diagnostics from encoder behavior; useful for ensuring both assembly syntaxes share semantic validation but preserve syntax-appropriate error locations.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-intel.s`
- Purpose: Intel-syntax counterpart to the full APX CCMP coverage.
- Important details: same major blocks as AT&T: `dfv` flag-set encodings, exhaustive condition-code/operand/width matrix, case-insensitive flag spellings, `{evex} cmp` aliasing to `ccmpt`, and condition-code alias spellings; Intel memory size annotations are explicit throughout.
- Integration/risk/study notes: validates the Intel parser maps into the same CCMP opcode/flag machinery as AT&T. Because the matrix is huge, it is the main regression net for Intel-form CCMP support and alias resolution.

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-reloc.s`
- Purpose: relocation test for symbolic immediates in APX `ccmpb*` forms.
- Important details: emits ELF object relocations for byte/word/dword/qword CCMP immediate operands to both register and memory targets, checking `R_X86_64_8/16/32/32S`.
- Integration/risk/study notes: this ties CCMP immediate encoding to ELF relocation selection; especially important because CCMP has many opcode families but relocation width must still follow operand size rules.

## `sources/llvm-project/llvm/test/MC/X86/apx/cet-att.s`
- Purpose: AT&T encoding coverage for APX-enabled CET write-shadow-stack instructions.
- Important details: tests `wrssd`, `wrssq`, `wrussd`, `wrussq` with one `{evex}` baseline case and one extended-register APX case each; memory addressing uses both standard and `%r28/%r29` extended bases, with `ERROR-COUNT-8` for i386 rejection.
- Integration/risk/study notes: these are security-related memory-write instructions, so this file mainly guards parser/encoder support for APX register-file expansion on CET opcodes.

## `sources/llvm-project/llvm/test/MC/X86/apx/cet-intel.s`
- Purpose: Intel-syntax mirror for APX CET shadow-stack write instructions.
- Important details: same four mnemonics and encodings as AT&T, expressed with explicit `dword ptr`/`qword ptr` memory operands and destination-last source register order.
- Integration/risk/study notes: syntax-parity test; helpful when studying CET instruction operand order differences between Intel and AT&T syntax while keeping identical EVEX bytes.
