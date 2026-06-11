## `sources/llvm-project/llvm/test/MC/X86/I286-64.s`
Purpose: MC assembler regression test for 80286-era system instructions in 64-bit mode. It validates both accepted AT&T syntax and the exact emitted bytes under `llvm-mc -triple x86_64-unknown-unknown --show-encoding`, checked with `FileCheck`.

Important symbols/configuration: the file is structured as `CHECK` pairs for disassembly text and `encoding:` bytes. Covered instructions are privilege/system-descriptor operations such as `clts`, `lar*`, `lsl*`, `lgdtq`, `lidtq`, `lldtw`, `lmsww`, `ltrw`, `sgdtq`, `sidtq`, `sldt*`, `smsw*`, `str*`, `verr`, `verw`. It exercises absolute disp32 memory forms, base/index addressing, negative disp8, register operands, operand-size suffixes, and REX effects on high registers (`%r11`, `%r13`, `%r14`).

Dependencies: relies on the X86 MC parser, instruction matcher, and encoder, plus `FileCheck`. The expected bytes reflect ModRM/SIB/disp handling, `0x66` operand-size override, and REX prefixes like `0x41/0x44/0x45/0x48/0x49`.

Integration role: this is targeted coverage for legacy protected-mode/system instructions that still assemble in 64-bit mode. It also checks canonicalization: e.g. source `lar %rax, %rax` is expected to print `larq %ax, %rax`, and `larl %r13d, %r13d` is expected to print with a 16-bit source operand.

Risks: these tests are brittle by design because they pin exact textual normalization and byte layout. A parser/printer change can fail them even if semantics stay valid. They do not execute instructions, so privilege/runtime behavior is intentionally out of scope.

Study notes: good file for learning how LLVM models descriptor-table instructions, how suffixes imply operand widths, and how 64-bit mode still uses legacy encodings plus REX rather than entirely new opcodes.

## `sources/llvm-project/llvm/test/MC/X86/I386-32.s`
Purpose: encoding test for 80386-class instructions in 32-bit mode, focused on bit-test family, string ops, `setcc`, shifts with double-precision (`shldl`/`shrdl`), and control-flow oddities like `jecxz`.

Important symbols/configuration: the `RUN` line uses `-triple i386-unknown-unknown`. Coverage includes `bsf*`/`bsr*`, `bt*`/`btc*`/`btr*`/`bts*`, `cmps*`, `ins*`, `lodsl`, `movs*`, `outs*`, `pusha/popա`-style forms, `pushf/popf`, `rep`/`repne` prefixes, `scasl`, `stosl`, and a large matrix of `setcc` memory encodings. The file explicitly checks operand-size override `0x66`, address-size override `0x67` for `jcxz`, ES segment override `0x26`, and prefix ordering with `rep`/`repne`.

Dependencies: depends on `llvm-mc` textual normalization and the X86 encoder for ModRM/SIB/disp32 addressing and immediate truncation. Several cases verify that `$-1` and `$255` produce the same 8-bit immediate encoding `0xff`.

Integration role: broad regression coverage for legacy-but-still-supported 32-bit assembler syntax, especially areas where prefix ordering and addressing forms are easy to regress.

Risks: the file contains visibly malformed duplicate `CHECK` fragments in the `setg 485498096` area (`encoding: [0x ...]` followed by a complete line). That suggests the test intentionally or accidentally carries a broken partial check; any cleanup changes may affect `FileCheck` behavior. As elsewhere, it validates encoding and printer output, not execution semantics.

Study notes: useful for seeing how LLVM treats string instructions as explicit `%es:(%edi)` / `%es:(%esi)` forms in printed output, how `setcc` always targets byte r/m operands, and how immediate bit indices are normalized to 8-bit encodings.

## `sources/llvm-project/llvm/test/MC/X86/I386-64.s`
Purpose: 80386-family instruction coverage in 64-bit mode. It checks how legacy instructions extend into x86-64 through REX prefixes, 64-bit operand forms, and segment/prefix interactions.

Important symbols/configuration: uses `-triple x86_64-unknown-unknown`. Covered areas include `bsf*`/`bsr*` across 16/32/64-bit widths, bit-test families through `btq`, string ops with `%gs:(%rsi)` source and `%es:(%rdi)` destination, `iretq`, `jrcxz`, `lzcntl`, `tzcntl`, sign/zero-extending moves (`movsbl`, `movswl`, `movzbl`, `movzwl`), `setcc` to memory and `%r14b`, and `shldl`/`shrdl` on extended registers.

Dependencies: depends on REX emission for extended GPRs and byte registers, prefix stacking (`0x65`, `0x66`, `0xf2`, `0xf3`, `0x48`), and canonical printer behavior. It also exercises absolute disp32 memory syntax in 64-bit mode via SIB-with-no-base encodings.

Integration role: fills the gap between pure i386 tests and x86-64-specific tests by verifying that older instructions remain available and correctly encoded with extended registers and 64-bit textual conventions.

Risks: there is a visibly truncated duplicate `CHECK` around `setge 64(%rdx,%rax)` before the complete line, similar to the 32-bit file. Tests are also sensitive to textual normalization for segment-qualified string ops and for whether byte-register forms require REX.

Study notes: especially useful for understanding how x86-64 preserves old opcodes while layering REX/prefix semantics on top, and how BMI-style mnemonics like `lzcntl`/`tzcntl` are encoded as rep-prefixed legacy opcodes.

## `sources/llvm-project/llvm/test/MC/X86/I486-32.s`
Purpose: MC encoding regression test for 80486-era instructions in 32-bit mode, mainly atomic/cache/system instructions and `bswap`.

Important symbols/configuration: checks `bswapl`, `cmpxchgl`, `cpuid`, `invd`, `invlpg`, `rsm`, `wbinvd`, and `xaddl`. Addressing coverage includes absolute disp32, base+index*scale, disp8, and register/register cases where legal.

Dependencies: relies on the i386 triple, exact opcode selection (`0x0f` extended opcode space), and correct ModRM/SIB/displacement emission. `cmpxchg` and `xadd` cases touch read-modify-write style instructions but only at encoding level.

Integration role: targeted regression coverage for late-486 instruction additions that are common sources of tablegen/decoder mismatches because they sit near privileged/system opcodes.

Risks: coverage is intentionally narrow: mostly 32-bit forms, no prefix variants, and no execution semantics. Any backend change to accepted aliases or textual printing could break the tests even if encodings remain valid.

Study notes: good compact reference for the boundary between core 386 arithmetic/control instructions and 486-added system/atomic instructions, especially `invlpg`, `cmpxchg`, and `xadd`.

## `sources/llvm-project/llvm/test/MC/X86/I486-64.s`
Purpose: 80486-family instruction coverage in 64-bit mode, emphasizing byte/word encodings with extended registers and system instructions that remain valid in x86-64 assemblers.

Important symbols/configuration: uses `x86_64-unknown-unknown`. It checks `bswapl %r13d`, `cmpxchg{b,w,l}`, `xadd{b,w,l}`, `cpuid`, `invd`, `invlpg`, `rsm`, and `wbinvd`. The file specifically stresses REX handling for `%r14b/%r14w/%r13d`, which is important because high byte-register addressing in x86-64 is encoding-sensitive.

Dependencies: depends on REX prefix generation, operand-size override for word forms, and the same MC/FileCheck pipeline as the other files. Memory operands cover disp32 absolute, base-only, base+index*scale, and negative disp8.

Integration role: complements the 32-bit 486 test by proving that these encodings survive correctly in long mode and with extended registers, which is relevant for assembler correctness more than runtime portability.

Risks: like the related files, this is brittle to printer normalization and exact prefix choices. It does not cover 64-bit operand variants of `cmpxchg`/`xadd`, so it is not exhaustive for x86-64 atomics.

Study notes: useful for seeing where long-mode support is just “legacy opcode + REX,” especially for byte/word atomics and `invlpg`.

## `sources/llvm-project/llvm/test/MC/X86/I86-32.s`
Purpose: very large baseline encoding test for older/legacy x86 instructions in 32-bit mode. It functions as a broad assembler conformance suite for arithmetic, logic, shifts/rotates, string ops, branches, stack ops, segment-register moves, and many special/obsolete instructions.

Important symbols/configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding` plus `FileCheck`. The file spans:
- obsolete/BCD-ish ops: `aaa`, `aad`, `aam`, `aas`, `daa`, `das`, `salc`
- arithmetic/logical families across byte/word/dword and memory/register/immediate forms
- ADX-family mnemonics visible here: `adcxl` and `adoxl`
- control flow: short `jcc`, `calll`, `ret*`, `loop*`, `lret*`, `int`, `int3`, `into`
- string ops and REP/REPNE variants
- segment register push/pop/mov, far-pointer loads `lds`/`les`
- unary ops and shifts/rotates with one-bit and `%cl` counts
- privilege/control ops like `cli`, `sti`, `hlt`
- a dense set of absolute and indexed addressing forms with positive/negative disp32 constants.

Dependencies: this file heavily exercises opcode selection rules, accumulator special encodings (`%al/%eax` short forms), operand-size overrides `0x66`, segment overrides `0x26`, lock/rep prefixes, and ModRM/SIB/displacement emission. It also depends on the assembler accepting many legacy mnemonics and printing them canonically.

Integration role: core regression net for the X86 MC layer. Because it spans so many legacy forms, it likely catches accidental changes in instruction tables, alias handling, immediate-width selection, and prefix ordering.

Risks: the file is intentionally huge and repetitive, so maintenance cost is high. Because it pins exact bytes and exact printed mnemonics, even benign canonicalization changes can cause wide fallout. It mixes ancient/obsolete instructions with newer mnemonics like `adcxl`/`adoxl`, so historical naming (`I86`) should not be read as strict ISA scoping.

Study notes: best viewed as an encoding atlas rather than a narrative test. It is especially useful for learning x86 encoding patterns: accumulator-special opcodes, unary group opcodes selected by ModRM.reg bits, prefix layering, and how the same instruction family scales across `b/w/l` widths and addressing modes.
