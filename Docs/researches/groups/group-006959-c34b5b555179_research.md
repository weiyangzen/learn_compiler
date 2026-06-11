## `sources/llvm-project/llvm/test/MC/X86/X87-64.s`
- Purpose: assembler encoding regression test for 64-bit x87 instructions in LLVM MC. Each instruction is assembled by `llvm-mc -triple x86_64-unknown-unknown --show-encoding` and matched with `FileCheck`.
- Important configuration: the `RUN:` line fixes 64-bit mode; `CHECK:` lines validate both the pretty-printed mnemonic and exact emitted bytes. The file exercises absolute disp32 operands, base-only, base+index, scaled index, positive/negative displacements, `%st(i)` stack operands, and no-operand x87 constants/control ops.
- Important visible symbol groups:
  - Arithmetic/compare: `fadd*`, `fsub*`, `fmul*`, `fdiv*`, `fcom*`, `fucom*`, including reversed and pop forms.
  - Integer bridge ops: `fiadd*`, `ficom*`, `fidiv*`, `fimul*`, `fisub*`, `fild*`, `fist*`.
  - State/control: `fldcw`, `fldenv`, `fnstcw`, `fnstenv`, `fnstsw`, `fnsave`, `frstor`, `fninit`, `fnclex`, `wait`.
  - Stack/constants/transcendentals: `fld1`, `fldpi`, `fldz`, `f2xm1`, `fcos`, `fsin`, `fsincos`, `fptan`, `fyl2x`, `fxtract`.
- Dependencies: LLVM’s X86 MC assembler/printer, FileCheck matching, AT&T syntax parsing, x87 opcode tables, and 64-bit addressing rules.
- Integration role: this is specification-by-example for the encoder. It protects operand-order aliases (`fadd %st,%st(4)` vs `fadd %st(4)`), operand-size suffix handling (`s/l/t/ll`), and opcode selection across the `0xd8`-`0xdf` x87 encoding space.
- Risks: high manual duplication makes gaps and copy/paste mistakes plausible; it verifies encoding only, not execution semantics or disassembly round-trip; alias-heavy x87 syntax is brittle if printer wording changes.
- Study notes: the file is easiest to read by families. Watch how memory width changes opcode byte groups, how `%st(i)` forms collapse to register-encoded low bytes, and how the repeated addressing patterns isolate ModRM/SIB/disp behavior from mnemonic behavior.

## `sources/llvm-project/llvm/test/MC/X86/XOP-32.s`
- Purpose: assembler encoding regression test for 32-bit X86 XOP-family instructions, plus related vector encodings appearing in the same coverage set, under `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important configuration: `RUN:` forces 32-bit mode; `CHECK:` lines assert exact bytes for each form. The file systematically varies memory addressing (`disp32`, `(%edx)`, `64(%edx,%eax)`, indexed large positive/negative displacements), register width (`%xmm` vs `%ymm` where applicable), and operand ordering.
- Important visible instruction families:
  - Fraction/rounding-like vector ops: `vfrczpd`, `vfrczps`, `vfrczsd`, `vfrczss`.
  - Multi-source/select/compare: `vpcmov`, `vpcomlt*`.
  - Permute-with-immediate: `vpermil2pd`, `vpermil2ps`.
  - Horizontal add/sub groups: `vphadd*`, `vphsub*`.
  - Multiply-accumulate families: `vpmacs*`, `vpmacss*`, `vpmadcs*`, `vpmadcss*`.
  - Rotate/shift families with immediate and variable forms: `vprot*`, `vpsha*`, `vpshl*`.
- Dependencies: LLVM X86 MC encoder/printer, FileCheck, AT&T syntax operand parser, 32-bit ModRM/SIB/disp encoders, and XOP/VEX prefix emission logic.
- Integration role: this is broad encoder coverage for uncommon vector instructions that are easy to regress because they mix legacy 32-bit addressing with modern multi-operand encodings, immediate bytes, and operand-order-sensitive syntax.
- Risks: coverage is wide but shallow on semantics; rare ISA features can drift if backend tables change; operand-order mistakes are a real hazard because many tests differ only by register/memory position and one trailing immediate/control byte.
- Study notes: read it as a matrix. Within one mnemonic family, LLVM is checking prefix selection, opcode byte, ModRM/SIB/disp encoding, lane width differences, and whether AT&T operand order maps to the right encoded register fields. The repeated large `485498096` / `-485498096` displacements are there to force full disp32 encoding and signed handling.
