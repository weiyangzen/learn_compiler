## `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/MipsAsmParser.cpp`

Partial file implementing LLVM’s MIPS target assembly parser. This chunk covers parser state, operand modeling, instruction matching/diagnostics, many pseudo-instruction expansions, register parsing, relocation-expression parsing, memory operand parsing, and many `.set` directive handlers.

**Purpose**

- Converts MIPS assembly syntax into `MCInst` objects and emits them through `MCStreamer` / `MipsTargetStreamer`.
- Handles MIPS-specific assembler behavior: ABI selection, feature toggles, macro expansion, delay slots, forbidden slots, PIC address materialization, relocation modifiers, register aliases, and directive state.
- Uses generated matcher data from `MipsGenAsmMatcher.inc`.

**Important Symbols And Configuration**

- `MipsAssemblerOptions`: mutable assembler state for `.set` directives:
  - `$at` register index.
  - reorder/noreorder.
  - macro/nomacro.
  - active `FeatureBitset`.
  - `AllArchRelatedMask` used by `selectArch()` to clear architecture-related features before toggling a new arch.
- `MipsAsmParser`: main target parser subclass of `MCTargetAsmParser`.
  - Tracks `ABI`, `AssemblerOptions`, current function, endianness, PIC state, `.cprestore`, `$gp`, forbidden-slot state, and register aliases from `.set`.
  - Feature helpers: `hasMips32r6()`, `inMicroMipsMode()`, `isGP64bit()`, `useOddSPReg()`, `useSoftFloat()`, etc.
  - Directive parsers include `.set at/noat`, `.set reorder/noreorder`, `.set macro/nomacro`, `.set msa/nomsa`, `.set mips16/nomips16`, `.set fp`, `.set oddspreg/nooddspreg`, `.set push/pop`, `.set softfloat/hardfloat`, and several feature-disabling directives.
- `MipsOperand`: parsed operand representation.
  - Kinds: immediate, memory, register index, token, register list.
  - Register classes are represented as broad `RegKind` bitmasks, then coerced during rendering.
  - Provides many matcher predicates such as `isGPRAsmReg()`, `isMemWithSimmOffset()`, `isScaledUImm()`, `isRegList16()`, and add/render methods like `addGPR32AsmRegOperands()` and `addMemOperands()`.

**Dependencies**

- LLVM MC layer: `MCAsmParser`, `MCStreamer`, `MCInst`, `MCExpr`, `MCSymbol`, `MCSubtargetInfo`, `MCInstrInfo`, `MCRegisterInfo`.
- MIPS target descriptions: ABI info, base info, streamer, register classes, opcode enums, relocation specifiers.
- ELF-specific logic appears in PIC symbol classification and `.rodata` emission.
- External command-line options:
  - `EmitJalrReloc`
  - `NoZeroDivCheck`
- Generated matcher code:
  - `GET_ASSEMBLER_HEADER`
  - `GET_OPERAND_DIAGNOSTIC_TYPES`

**Integration Role**

- `parseInstruction()` tokenizes the mnemonic and operands, then `matchAndEmitInstruction()` calls the generated matcher.
- `processInstruction()` is the central post-match path:
  - Validates branch ranges/alignment.
  - Warns on deprecated `ssnop` and division by zero.
  - Converts PIC `j` to `beq $zero,$zero`.
  - Expands PIC `jal symbol` into address load plus `jalr`, optionally emitting `R_MIPS_JALR` / `R_MICROMIPS_JALR`.
  - Expands memory instructions whose offsets cannot fit.
  - Handles microMIPS immediate restrictions and GP-relative load optimization.
  - Manages delay slots, forbidden slots, `.set noreorder/reorder`, and `.cprestore` restore emission.
- `tryExpandInstruction()` dispatches many pseudo opcodes to expansion helpers: load immediates, address loads, branch macros, div/rem macros, unaligned loads/stores, comparison aliases, rotations, multiply overflow macros, doubleword load/store macros, MT aliases, etc.
- Relocation parsing supports operators such as `%hi`, `%lo`, `%got`, `%got_disp`, `%call16`, `%pcrel_hi`, TLS-related forms, and nested prefix operators.

**Risks And Edge Cases**

- Macro expansion frequently requires `$at`; `.set noat` causes parse errors for many pseudo-instructions.
- PIC address expansion is ABI-sensitive and has explicit unsupported cases, including large N32/N64 offsets and some XGOT/microMIPS FIXME paths.
- Delay slot and forbidden-slot handling mutates emitted directive state; regressions here can change instruction scheduling semantics.
- Memory offset expansion is split between 16-bit and 9-bit forms and depends on load/store kind, destination register class, base/destination aliasing, ABI pointer width, and relocation form.
- Several expansions depend on endianness, especially unaligned loads/stores and doubleword/FPU constant handling.
- Some parser behavior intentionally matches GAS compatibility, including special cases for pseudo-branches involving `$zero`.
- The chunk ends mid-`parseSetAssignment()`, so later directive handling and file registration are not visible here.

**Study Notes**

- Start with `processInstruction()` to understand the full parse-match-expand-emit pipeline.
- Then read `MipsOperand` because matcher predicates and render methods explain how textual operands become concrete register classes/immediates.
- For ABI/binary-tooling behavior, focus on `loadAndAddSymbolAddress()`, `parseRelocExpr()`, memory expansion helpers, and PIC `jal` handling.
- For assembler-state behavior, focus on `MipsAssemblerOptions`, `.set push/pop`, feature toggling helpers, and `$at` handling.
