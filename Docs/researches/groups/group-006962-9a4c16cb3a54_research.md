## `sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-att.s`
- Purpose: MC encoding/pretty-print test for APX `cfcmov*` conditional fused-CMOV forms in AT&T syntax. It covers many condition codes (`b/be/l/le/ae/a/ge/no/np/ns/ne/p/s/e`), 16/32/64-bit widths, 2-operand and 3-operand forms, register and memory operands, and APX extended registers `%r16`-`%r31`.
- Important details: `llvm-mc -triple x86_64 --show-encoding` output is checked with `FileCheck`; opcode byte changes track condition selection while EVEX fields track width/register class/addressing. Integration-wise this is assembler coverage for APX condition-code instruction tables; main risk is matrix-style omissions or operand-order regressions because the file is largely hand-enumerated.

## `sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-intel.s`
- Purpose: Intel-syntax companion to the AT&T `cfcmov` coverage, validating the same APX encodings and condition-code matrix under `-x86-asm-syntax=intel -output-asm-variant=1`.
- Important details: It checks Intel operand ordering, explicit `word/dword/qword ptr` memory typing, and canonical printed mnemonics like `cfcmovb`, `cfcmovbe`, etc. Integration role is parser/printer parity across syntax modes; study note is that this file is best compared line-for-line with the AT&T version to isolate syntax-only differences from encoding behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/cfi-reg.s`
- Purpose: Verifies `.cfi_offset` numeric register ids `130..145` print back as APX `%r16`..`%r31` in emitted assembly for x86_64 ELF.
- Important details: Dependency is `llvm-mc -triple x86_64-pc-linux-gnu` plus `FileCheck`, with no encoding checks because this exercises CFI register-name mapping rather than instruction emission. Integration-wise it protects DWARF/CFI register tables for APX; risk is silent unwind/debug breakage if numbering drifts.

## `sources/llvm-project/llvm/test/MC/X86/apx/cmov-att.s`
- Purpose: Tests APX EVEX `cmov*` encodings in AT&T syntax, including all major condition codes, register/memory source variants, and 3-operand forms that write a distinct destination register.
- Important details: Dual RUN lines also assert `i386` rejection, with `# ERROR-COUNT-96` guarding that these forms stay x86_64-only. This is core assembler validation for APX generalized CMOV semantics; study note is the EVEX P2 byte differentiates condition code, while memory vs register forms show the APX 2-op/3-op split.

## `sources/llvm-project/llvm/test/MC/X86/apx/cmov-intel.s`
- Purpose: Intel-syntax mirror of APX `cmov*` testing, covering the same condition matrix and 2-op/3-op operand shapes.
- Important details: It validates Intel destination-first printing and explicit memory-size rendering, again under `llvm-mc --show-encoding`. Integration role is syntax-front-end parity; main risk is operand-order confusion because Intel `cmov` here encodes the same instructions as the AT&T file but presents them differently.

## `sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-att.s`
- Purpose: Exercises APX `cmpccxadd` family encodings in AT&T syntax for many condition codes (`cmpaxadd`, `cmpbexadd`, `cmpbxadd`, etc.) over dword/qword memory destinations.
- Important details: The file mixes `{evex}` legacy-register cases with native APX `%r18+` cases and checks `i386` rejection. Integration-wise this stresses 4-operand-style EVEX/APX instruction definitions with condition-dependent opcodes; risk is misbinding the opcode byte to the wrong condition alias or mishandling memory-only destination forms.

## `sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-intel.s`
- Purpose: Intel-syntax companion for `cmpccxadd`, validating the same condition/opcode matrix and typed memory destination rendering.
- Important details: The memory operand is always the printed destination (`dword/qword ptr [...]`), followed by the two register operands, matching Intel syntax expectations. This protects the Intel parser/printer path for a nontrivial APX instruction family; study note is that the file is useful for confirming operand reordering rather than new encoding coverage.

## `sources/llvm-project/llvm/test/MC/X86/apx/crc32-att.s`
- Purpose: Tests EVEX/APX `crc32` encodings in AT&T syntax for byte/word/dword/qword sources, both register and memory, including extended APX registers.
- Important details: It explicitly requires x86_64 and rejects i386, and distinguishes legacy `{evex}` spellings from APX `%r16+` encodings. Integration role is assembler support for APX register extensions on an existing instruction; risk is width confusion because `crc32b` writes either 32-bit or 64-bit destinations depending on operand form.

## `sources/llvm-project/llvm/test/MC/X86/apx/crc32-intel.s`
- Purpose: Intel-syntax version of the `crc32` APX coverage, checking canonical Intel printing with explicit memory sizes.
- Important details: The same opcode bytes are validated while operand order flips to destination-first (`crc32 r23, r19`, `crc32 ecx, word ptr [...]`). This ensures consistent Intel front-end behavior; study note is that the file clarifies how source width is inferred from the memory type rather than the mnemonic suffix.

## `sources/llvm-project/llvm/test/MC/X86/apx/ctest-att.s`
- Purpose: Large AT&T-syntax matrix test for APX `ctest*` conditional-test instructions, including immediate/register vs register/memory forms, all major condition-code variants, `{dfv=of}` decoration, aliasing of `{evex} test*`, and condition-code synonyms.
- Important details: It also enforces x86_64-only support with `# ERROR-COUNT-288`; the EVEX P2 nibble encodes the condition selector while operand width changes mnemonic suffixes `b/w/l/q`. Integration-wise this is dense assembler/parser coverage for a new APX instruction family plus alias handling; main risk is accidental alias/condition collapse because many spellings intentionally map to the same encoding.

## `sources/llvm-project/llvm/test/MC/X86/apx/ctest-intel.s`
- Purpose: Intel-syntax mirror of the `ctest*` matrix, covering the same condition codes, `{dfv=of}` attribute, aliases, immediate/register/memory combinations, and synonym spellings.
- Important details: It checks Intel-style size-annotated memory operands and destination/source ordering, plus alias printing for `{evex} test`. Integration role is parity for a very syntax-sensitive instruction family; study note is that this file is primarily about parser/pretty-printer stability because the encoding matrix already exists in the AT&T version.

## `sources/llvm-project/llvm/test/MC/X86/apx/dec-att.s`
- Purpose: Tests APX EVEX `dec` in AT&T syntax for unary forms and APX two-destination forms, both register and memory, with optional `{nf}` no-flags decoration.
- Important details: `{evex} dec* reg/mem` and `{nf}` versions validate EVEX unary encodings, while `dec* src, dst` checks APX 3-operand-style writeback forms; i386 rejection is enforced. Integration-wise this guards flag-control and APX generalized unary arithmetic encoding; risk is conflating unary legacy semantics with new explicit-destination APX forms.

## `sources/llvm-project/llvm/test/MC/X86/apx/dec-intel.s`
- Purpose: Intel-syntax companion for APX `dec`, validating both unary and explicit destination forms with `{nf}`.
- Important details: It confirms Intel rendering like `dec bl, bl` or `dec r9, qword ptr [...]`, which differs materially from legacy Intel `dec` expectations. This protects Intel syntax support for APX unary extensions; study note is that the explicit two-operand form is the unusual part to watch.

## `sources/llvm-project/llvm/test/MC/X86/apx/div-att.s`
- Purpose: Covers APX EVEX and `{nf}` forms of unsigned `div` in AT&T syntax over byte/word/dword/qword register and memory operands.
- Important details: Only unary divisor operands are present, matching ISA semantics; the test mostly proves EVEX prefix acceptance and correct ModRM encoding, while rejecting i386. Integration role is APX flag-control support on existing divide instructions; risk is limited but high impact because divide encodings are old and easy to break with APX prefix plumbing.

## `sources/llvm-project/llvm/test/MC/X86/apx/div-intel.s`
- Purpose: Intel-syntax version of APX `div` coverage for unary register and memory operands with `{evex}` and `{nf}`.
- Important details: It checks typed memory printing only, since `div` has no alternate operand ordering to stress. Integration-wise this is syntax parity for APX prefix handling; study note is that any failure here likely points to shared unary-op parsing rather than divide-specific semantics.

## `sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-att.s`
- Purpose: Tests APX-capable `enqcmd` and `enqcmds` encodings in AT&T syntax for 32-bit and 64-bit addressing/register cases, including `%r18+` extended registers.
- Important details: Both instruction variants are checked with and without address-size override (`%eax/%ebx` and `%r28d/%r29d` forms produce `0x67`), and i386 rejection is enforced. Integration role is assembler coverage for system/instruction forms with zmmword memory operands; risk is address-size/register-class handling rather than opcode selection.

## `sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-intel.s`
- Purpose: Intel-syntax mirror for `enqcmd/enqcmds`, emphasizing `zmmword ptr` rendering and 32-bit vs 64-bit addressing forms.
- Important details: The encoded bytes match the AT&T file exactly while operand order becomes register first, memory second. This protects Intel parser/printer behavior for queue-command system instructions; study note is that explicit `zmmword ptr` is semantically important here.

## `sources/llvm-project/llvm/test/MC/X86/apx/evex-format-att.s`
- Purpose: Format-focused AT&T test that samples many instruction classes to verify EVEX/APX encoding layouts across ModRM categories (`MRMDestMem`, `MRMSrcMem`, `MRM0m`...`MRM7r`, CC forms, NoCD8 forms).
- Important details: It mixes vector instructions with APX scalar integer ops (`addq`, `cfcmovbq`, `cmpbexadd`, `bzhiq`, `setzuo`, `negq/notq`) to ensure shared encoder tables produce correct bytes for each addressing/operand template. Integration role is regression coverage for the encoder’s format abstractions rather than single instructions; study note is that comments name the internal instruction format class being exercised.

## `sources/llvm-project/llvm/test/MC/X86/apx/evex-format-intel.s`
- Purpose: Intel-syntax partner to the EVEX format sampler, validating the same internal format categories under Intel printing.
- Important details: It includes one disabled `vscatterpf0dps` check noting an `AsmParser` bug, which is valuable context about known parser limitations without blocking the rest of the suite. Integration-wise this confirms syntax-independent encoding templates stay aligned; risk is mostly operand-order or memory-size spelling drift in the Intel printer.

## `sources/llvm-project/llvm/test/MC/X86/apx/idiv-att.s`
- Purpose: AT&T-syntax coverage for APX EVEX and `{nf}` signed divide (`idiv`) across all operand widths and register/memory divisor forms.
- Important details: The structure mirrors `div-att.s`, with only opcode-extension differences (`/7` group vs `/6` for `div`) and enforced x86_64-only support. Integration role is APX prefix enablement for signed divide; study note is that `idiv` and `div` should be read together because they test the same parser/encoder paths with adjacent ModRM group slots.

## `sources/llvm-project/llvm/test/MC/X86/apx/idiv-intel.s`
- Purpose: Intel-syntax equivalent of APX `idiv` testing for unary operand forms with `{evex}` and `{nf}`.
- Important details: It validates typed memory operand printing and exact encoding parity with the AT&T file. Integration role is straightforward Intel front-end parity; risk is low and mostly shared with `div-intel.s`.

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-att.s`
- Purpose: Comprehensive AT&T-syntax APX `imul` coverage for immediate forms (`6b/69`), unary implicit-result forms, 2-operand forms, 3-operand APX destination forms, register and memory sources, and `{nf}` variants.
- Important details: It spans byte through qword, distinguishes short vs full immediates, and enforces x86_64-only support with `# ERROR-COUNT-64`. Integration role is major because `imul` exercises many encoding families and APX destination-generalization; risk is high around operand-form disambiguation and immediate-size/relocation behavior.

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-intel.s`
- Purpose: Intel-syntax companion for the full APX `imul` matrix, covering the same immediate/unary/binary/ternary forms and `{nf}` support.
- Important details: Intel order makes the APX extensions especially visible (`imul r9, qword ptr [...], 123456`, `imul r9, r9, qword ptr [...]`), so this file strongly validates parser form resolution. Integration-wise it protects the most overloaded integer-multiply syntax path in the Intel front end; study note is that comparing it with the AT&T file clarifies which operands are true destinations.

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-reloc.s`
- Purpose: Object-file relocation test for APX `imul` immediates, verifying that symbolic immediates on EVEX and `{nf}` forms produce the expected relocation kind by width.
- Important details: `llvm-mc -filetype=obj | llvm-readobj -r` is used instead of `--show-encoding`; expected relocations are `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` for `imulw/imull/imulq`. Integration role is ABI/tooling coverage for assembler->object emission; main risk is wrong signedness or width selection on relocations, which would not be caught by plain encoding tests.
