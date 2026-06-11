## `sources/llvm-project/llvm/test/MC/X86/I86-64.s`
- Purpose: large `llvm-mc` + `FileCheck` regression corpus for x86-64 AT&T syntax instruction encoding, validating MC-layer byte emission across scalar integer ops, string ops, branches, rotates/shifts, segment-register moves, and special forms like `adcx*`/`adox*`.
- Important configuration: `// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s` fixes 64-bit target mode and checks printed encodings, not execution semantics.
- Important symbols/patterns: exhaustive operand-shape coverage for many mnemonics using absolute disp32 addresses like `485498096`, base-only, base+index*scale, positive/negative 8-bit displacements, register-register, register-memory, memory-register, and width variants `b/w/l/q`; repeated use of high registers like `%r13d`, `%r14b`, `%r14w` stresses REX prefix handling.
- Dependencies: depends on LLVM MC parser, X86 assembler printer/encoder, and FileCheck text matching; no external includes or macros.
- Integration role: acts as a broad encoding contract for the X86 backend, especially around ModRM/SIB/displacement formation, operand-size override `0x66`, REX prefixes, and special opcode-map cases.
- Risks: because the file is extremely dense and repetitive, it is easy to miss accidental drift in one operand form when updating assembler tables; broad textual coverage also means harmless formatting changes can break tests.
- Study notes: useful as a catalog of how LLVM expects AT&T syntax to lower into bytes; compare families like `add*`/`adc*`/`sbb*`, string instructions with `rep`/`repne`, and shift/rotate one-bit vs `%cl` forms to learn opcode-map structure.

## `sources/llvm-project/llvm/test/MC/X86/INVPCID-32.s`
- Purpose: verifies 32-bit encoding of `invpcid`.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; checks only encoder output.
- Important symbols/patterns: covers indexed, absolute, base+disp, base+index, and dereference-only memory operands, always paired with `%eax`; the opcode bytes are fixed under `0x66 0x0f 0x38 0x82`.
- Dependencies: LLVM MC X86 parser/encoder and FileCheck.
- Integration role: isolates one architectural instruction so backend changes to ModRM/SIB or operand typing for `invpcid` are caught without noise from unrelated instructions.
- Risks: narrow register coverage means this file mainly protects addressing-mode correctness, not the full register-space behavior.
- Study notes: the test shows `invpcid` is modeled as memory source plus GPR destination/control operand in LLVM’s AT&T syntax for i386.

## `sources/llvm-project/llvm/test/MC/X86/INVPCID-64.s`
- Purpose: 64-bit counterpart to the 32-bit `invpcid` encoding test.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: uses `%r15` to force REX handling, and covers absolute disp32, base, base+index*4, negative disp8, base+index, and dereference-only addressing.
- Dependencies: same LLVM MC + FileCheck path as other MC tests.
- Integration role: validates that `invpcid` picks up the required `0x44` REX prefix when extended registers are used and that 64-bit addressing encodes correctly.
- Risks: limited operand diversity; this is a focused smoke test, not a full matrix.
- Study notes: comparing with `INVPCID-32.s` is a clean way to see how x86-64 adds REX bytes while keeping the core opcode map stable.

## `sources/llvm-project/llvm/test/MC/X86/Inputs/crlf.s`
- Purpose: input fixture for tests that need DOS/CRLF line endings.
- Important symbols/configuration: contains only `t1` and `t2` plus a comment stating the file must be DOS formatted.
- Dependencies: intended to be consumed by other tests, not run standalone.
- Integration role: protects lexer/source-manager handling of CRLF assembly sources.
- Risks: the key property is file formatting, so editors or normalization tools can silently invalidate the fixture without changing visible content.
- Study notes: the semantic content is irrelevant; the line-ending encoding is the real test surface.

## `sources/llvm-project/llvm/test/MC/X86/Inputs/pad-align-with-debug.s`
- Purpose: alignment/debug-info regression fixture for padding behavior, referenced by the `PR48742` comment.
- Important symbols/configuration: uses `.text`, `.p2align`, labels `foo`, `L1`-`L7`, `.file 1 "foo.c"`, and `.loc 1 1234 5`; control flow mixes compares, jumps, loop-like scanning, and returns.
- Dependencies: depends on assembler support for alignment directives and DWARF line/file directives.
- Integration role: provides a concrete code layout where alignment padding interacts with debug locations, likely to verify emitted padding or debug mapping stability.
- Risks: subtle because behavior depends on placement between `.p2align` directives and debug directives; small instruction-size changes could shift labels and expose backend/layout bugs.
- Study notes: compare directly with the `without-debug` fixture to isolate the effect of `.file`/`.loc` on alignment padding.

## `sources/llvm-project/llvm/test/MC/X86/Inputs/pad-align-without-debug.s`
- Purpose: non-debug twin of the `pad-align-with-debug` fixture for alignment regression testing.
- Important symbols/configuration: same `.text`, `.p2align`, `foo`, `L1`-`L7`, and branch structure, but no `.file` or `.loc`.
- Dependencies: assembler alignment/layout logic only.
- Integration role: baseline case for comparing padding/layout behavior without DWARF metadata in the stream.
- Risks: easy to let this drift from the debug version when editing, which would weaken A/B comparisons.
- Study notes: most useful when diffed against the debug variant; identical control flow means any result difference should come from debug directives, not code structure.

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-att.s`
- Purpose: 32-bit AT&T syntax encoding test for Intel Key Locker instructions.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`; checks textual disassembly plus raw bytes.
- Important symbols/patterns: covers `aesdec128kl`, `aesdec256kl`, `aesenc128kl`, `aesenc256kl`, `encodekey128`, `encodekey256`, `loadiwkey`, and the wide forms `aesdecwide*kl` / `aesencwide*kl`; addressing tests include scaled-index, base-only, absolute, positive/negative displacements.
- Dependencies: relies on MC recognition of Key Locker mnemonics and 32-bit addressing encodings.
- Integration role: backend feature test for newer crypto opcodes and their operand forms, including instructions with implicit destinations versus explicit XMM operands.
- Risks: these instructions are niche and opcode-dense, so regressions are likely during tablegen/opcode-map refactors; wide/non-wide forms are especially easy to confuse.
- Study notes: good reference for how LLVM spells Key Locker in AT&T syntax and how closely related mnemonics differ only by opcode byte.

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/keylocker-intel.s`
- Purpose: Intel-syntax mirror of the 32-bit Key Locker encoding tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` ensures parsing and pretty-printing use Intel syntax.
- Important symbols/patterns: instruction set matches the AT&T file; operand order is Intel-style and memory operands use bracket syntax like `[esp + 8*esi + 268435456]`.
- Dependencies: same encoder path as the AT&T test, plus Intel-syntax parser/printer paths.
- Integration role: ensures syntax frontend differences do not alter encoding for Key Locker instructions.
- Risks: parser-only bugs can appear here even when AT&T tests pass, especially around scaled addresses and single-operand wide forms.
- Study notes: compare one-to-one with `keylocker-att.s` to learn LLVM’s syntax transformation rules without changing opcode expectations.

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-att.s`
- Purpose: 64-bit AT&T syntax Key Locker encoding coverage.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: same Key Locker family as the 32-bit file, but now stresses REX prefixes, extended registers like `%r8`, `%r14`, `%xmm6`, `%xmm7`, and RIP-relative forms like `(%rip)`.
- Dependencies: 64-bit X86 MC encoding, including RIP-relative addressing and extended-register encoding.
- Integration role: validates that the feature works under x86-64 addressing/register rules, not just in i386 mode.
- Risks: RIP-relative and extended-register combinations are common sources of encoding regressions; wide forms without explicit XMM destinations remain easy to mis-handle.
- Study notes: this file is particularly useful for seeing how Key Locker opcodes combine with REX and RIP-relative addressing.

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-intel.s`
- Purpose: Intel-syntax mirror of the 64-bit Key Locker tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` with x86-64 triple.
- Important symbols/patterns: mirrors the AT&T file exactly, including `[rip]`, high registers, and wide/non-wide forms.
- Dependencies: Intel parser/printer plus 64-bit encoder.
- Integration role: confirms syntax-mode independence for 64-bit Key Locker support.
- Risks: Intel syntax around RIP-relative memory operands and scaled-index addressing is a common parser edge case.
- Study notes: useful paired reading with the AT&T variant to separate syntax concerns from opcode concerns.

## `sources/llvm-project/llvm/test/MC/X86/LWP-32.s`
- Purpose: 32-bit encoding regression test for AMD LWP instructions.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important symbols/patterns: covers `llwpcb`, `slwpcb`, `lwpins`, and `lwpval`; `lwpins`/`lwpval` include immediate `$0`, memory/register source variations, and a `%edx` destination.
- Dependencies: X86 MC support for the LWP extension and FileCheck.
- Integration role: protects rarely used opcode encodings that may not get coverage from mainstream tests or application code.
- Risks: niche ISA support is prone to accidental breakage or removal during cleanup because few other tests exercise it.
- Study notes: the emitted encodings show these instructions use unusual multi-byte opcode sequences plus trailing immediate fields, making them helpful examples of nonstandard X86 forms.

## `sources/llvm-project/llvm/test/MC/X86/LWP-64.s`
- Purpose: 64-bit LWP encoding coverage.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: tests both 32-bit and 64-bit destination forms such as `%r15d` vs `%r15`, and `%r13d` vs `%r13` for `llwpcb`/`slwpcb`; addressing modes cover absolute, base, base+index*4, negative disp8, and register-source forms.
- Dependencies: 64-bit MC encoding with REX-width distinctions.
- Integration role: ensures LWP instructions honor operand-width distinctions and 64-bit addressing/register encodings.
- Risks: width-sensitive opcodes are easy to regress because the distinction is carried in opcode/prefix bits rather than mnemonic spelling alone.
- Study notes: this is a good minimal example of LLVM testing one mnemonic across both logical operand sizes in x86-64 mode.

## `sources/llvm-project/llvm/test/MC/X86/MMX-32.s`
- Purpose: broad 32-bit MMX encoding regression suite.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important symbols/patterns: covers `emms`, `maskmovq`, move/store instructions (`movd`, `movq`, `movntq`), arithmetic/logical MMX ops (`padd*`, `psub*`, `pand`, `por`, `pxor`), comparisons, packing/unpacking, shuffles, and shift forms with immediates and MMX operands.
- Dependencies: MMX parser/encoder paths, ModRM/SIB/displacement handling, and FileCheck.
- Integration role: acts as a comprehensive contract for legacy MMX instruction encoding under 32-bit addressing, including memory, register, and immediate forms.
- Risks: like `I86-64.s`, density and repetition make maintenance error-prone; legacy ISA support can also be under-tested elsewhere.
- Study notes: the file is a compact map of MMX opcode families; repeated addressing patterns make it easy to focus on opcode differences between related instructions.
