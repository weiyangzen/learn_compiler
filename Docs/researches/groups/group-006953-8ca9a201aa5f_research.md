## `sources/llvm-project/llvm/test/MC/X86/FMA-64.s`
Purpose: exhaustive MC encoding regression for x86-64 FMA-family instructions under `llvm-mc --show-encoding`, checked with `FileCheck`.

Important symbols/configuration: the only harness config is `-triple x86_64-unknown-unknown`. The file covers `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*`, across `132/213/231` operand orderings, `pd/ps/sd/ss` element types, and both `xmm` and `ymm` forms. It systematically varies registers (`xmm/ymm6/7/9/15`) and addressing modes: absolute disp32, base only, base+index, base+index*4, no displacement, `disp8` `±64`, and negative indexed displacements.

Dependencies: depends on LLVM’s X86 MC assembler/parser/encoder, VEX encoding logic, pretty-printing of canonical assembly text, and `FileCheck` string matching.

Integration role: this is a dense conformance matrix for binary-tooling correctness. It protects opcode selection, VEX prefix fields, register-extension bits, vector-length bits, scalar vs packed opcode choice, and ModRM/SIB/displacement encoding in 64-bit mode.

Risks: the file is extremely repetitive and likely generator-produced; manual edits are high-risk because one missed opcode byte or one wrong VEX prefix field silently narrows coverage. Because it checks printed mnemonic plus raw bytes, any intended canonicalization change can require broad churn.

Study notes: read it as a grid, not as individual cases. The opcode byte changes track operation family/order (`0x98/0xa8/0xb8/...`), while the VEX bytes change with register class, lane width, and element type. The `(%rdx)`, `64(%rdx)`, `64(%rdx,%rax)`, and `64(%rdx,%rax,4)` clusters are the clearest places to study ModRM/SIB effects.

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE-32.s`
Purpose: verifies 32-bit MC encodings for `fxsave` and `fxrstor`.

Important symbols/configuration: `-triple i386-unknown-unknown`. The file covers both mnemonics with indexed addressing, base-only addressing, absolute disp32 memory operands, and simple base/index forms. Encodings differ mainly in the ModRM reg field: `fxsave` uses `/0`, `fxrstor` uses `/1`.

Dependencies: LLVM X86 MC encoding for legacy `0F AE /r` forms plus `FileCheck`.

Integration role: regression coverage for state-save/state-restore instruction encoding in 32-bit mode, relevant to assemblers, debuggers, low-level runtimes, and ABI-sensitive tooling that emits or inspects floating-point/SSE context management instructions.

Risks: coverage is intentionally narrow to addressing/encoding shape; it does not exercise privilege/runtime behavior. Absolute-address tests are important because they pin 32-bit non-RIP-relative memory syntax.

Study notes: compare paired `fxsave`/`fxrstor` lines with identical operands to isolate the ModRM opcode-extension change. The `485498096` and `-485498096` style literals are there to lock down full disp32 emission, not semantics.

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE-64.s`
Purpose: x86-64 encoding regression for `fxsave`/`fxrstor` without the explicit `64` mnemonic suffix.

Important symbols/configuration: `-triple x86_64-unknown-unknown`. It covers absolute disp32 memory syntax, base-only, base+index, base+index*4, and signed `disp8` `±64`. Encodings remain legacy `0F AE /0` and `/1` without a `REX.W` prefix.

Dependencies: LLVM X86 MC 64-bit address encoding rules and `FileCheck`.

Integration role: ensures the assembler emits the ordinary 64-bit-mode forms of FXSAVE/FXRSTOR with correct ModRM/SIB/displacement bytes, which matters for context-switch/runtime code generation and instruction-byte fidelity in tooling.

Risks: easy to confuse with `fxsave64`/`fxrstor64`; this file specifically verifies the non-`REX.W` forms, so a future refactor that folds the forms together could regress subtle opcode-prefix selection.

Study notes: contrast this file with `FXSAVE64-64.s`; the operand shapes are nearly identical, but this file lacks the leading `0x48`.

## `sources/llvm-project/llvm/test/MC/X86/FXSAVE64-64.s`
Purpose: verifies the explicit `fxsave64`/`fxrstor64` mnemonics in x86-64 mode.

Important symbols/configuration: `-triple x86_64-unknown-unknown`. Every checked encoding adds `0x48` before `0x0f,0xae,...`, exercising the `REX.W`-selected variant of the state-save/state-restore instructions. Addressing coverage mirrors the non-`64` test file.

Dependencies: LLVM MC handling of mnemonic aliases/variants, `REX.W` emission, and standard X86 memory operand encoding.

Integration role: guards the assembler’s distinction between ordinary FXSAVE/FXRSTOR and the explicit 64-bit save-area forms, which is directly binary-interface relevant.

Risks: the semantic difference is encoded almost entirely by one prefix byte, so regressions are easy to miss without byte-level tests like this.

Study notes: treat this as a differential test against `FXSAVE-64.s`; the main learning point is when LLVM chooses to materialize `REX.W` for these mnemonics.

## `sources/llvm-project/llvm/test/MC/X86/I186-32.s`
Purpose: 32-bit encoding regression for 80186-era instructions and immediate-count shift/rotate forms.

Important symbols/configuration: `-triple i386-unknown-unknown`. Covered instructions include `bound`, `enter`, `leave`, `pusha/popa`, short-immediate `push`, `ins*`/`outs*` with `rep/repne`, `imull $imm8`, and a large matrix of `rol/ror/rcl/rcr/shl/shr/sar` for byte/word/dword operands across register and memory forms. Operand-size override `0x66`, segment overrides (`%es`), and both signed/unsigned disp32 spellings appear.

Dependencies: LLVM X86 MC support for legacy 186 instructions, prefix ordering, ModRM/SIB/displacement encoding, and mnemonic aliases like `pushal/pushaw`, `popal/popaw`.

Integration role: this is a legacy ISA compatibility suite. It protects assembler support for old-but-still-decodable opcodes, especially important for disassembler/assembler round-tripping and test completeness across historical X86 subsets.

Risks: the shift/rotate blocks are highly repetitive and depend on opcode-extension fields (`/0`..`/7`) plus operand-size prefixes; small mistakes can swap operations while still looking superficially plausible. String I/O forms also depend on exact prefix order.

Study notes: the repeated `$0` shift-count cases are there to exercise the `C0/C1 ib` encodings, not to test useful runtime behavior. Compare `b/l/w` variants to see how `0x66` and opcode `C0` vs `C1` separate width classes.

## `sources/llvm-project/llvm/test/MC/X86/I186-64.s`
Purpose: 64-bit counterpart to the 186 test, validating how these legacy instructions encode in long mode.

Important symbols/configuration: `-triple x86_64-unknown-unknown`. It covers `enter`, `leave`, `ins*`/`outs*`, `pushq $imm8`, `imull $imm8` on extended regs, and extensive `rol/ror/rcl/rcr/shl/shr/sar` coverage for `b/w/l/q` widths over absolute disp32, base, indexed, and extended-register operands. It also checks segment overrides using `%gs` and REX-prefixed register encodings such as `%r13d`, `%r14b`, `%r14w`.

Dependencies: LLVM long-mode MC encoding, REX prefix selection, legacy prefix coexistence (`0x66`, segment overrides, `rep/repne`), and absolute-address encoding rules in 64-bit mode.

Integration role: ensures LLVM keeps old instructions usable in 64-bit assembly syntax and emits correct REX/prefix combinations, which is important for assemblers and binary rewriting tools even when the ISA subset is archaic.

Risks: long-mode absolute-memory syntax and extended-register encodings are easy to break when sharing code with 32-bit paths. Prefix ordering with `rep` plus segment override plus operand-size override is especially fragile.

Study notes: the best contrast points are the register cases (`%r13d`, `%r14b`, `%r14w`) and the `q` forms, which show exactly where `REX`/`REX.W` enters encodings that were prefix-free in 32-bit mode.

## `sources/llvm-project/llvm/test/MC/X86/I286-32.s`
Purpose: 32-bit MC regression for 80286/protected-mode system instructions and related descriptor-table operations.

Important symbols/configuration: `-triple i386-unknown-unknown`. Covered mnemonics include `clts`, `lar`, `lsl`, `lldt`, `ltr`, `verr`, `verw`, `sldt`, `str`, `smsw`, and `lmsw`, with register and memory forms where applicable. The file exercises operand-size distinctions (`sldtw` vs `sldtl`, `strw` vs `strl`, `smsww` vs `smswl`) and a wide range of memory addressing patterns.

Dependencies: LLVM X86 MC encoder for privileged/system instructions, ModRM opcode extensions, operand-size override handling, and `FileCheck`.

Integration role: protects a binary-tooling-sensitive corner of the ISA: descriptor-table and machine-status instructions used by kernels, hypervisors, emulators, and low-level debuggers. Even if rarely emitted by ordinary code, assemblers must encode them exactly.

Risks: several instructions are differentiated only by ModRM opcode extension or width suffix, so regressions can be subtle. The file tests encoding only; it does not validate privilege checks or execution semantics.

Study notes: use the `lar`/`lsl` pairs to study reg-reg vs mem-reg forms, and the `sldt/str/smsw` blocks to see how LLVM maps width suffixes onto `0x66` and register-vs-memory encodings.
