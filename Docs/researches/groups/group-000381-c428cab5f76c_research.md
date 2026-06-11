## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t05_cmp.s`

This is an H8/300SX disassembly corpus for `cmp` encodings, not an executable program in any meaningful sense. It defines `_start`, sets `.h8300sx`, emits a long matrix of `cmp.b`, `cmp.w`, and `cmp.l` forms, and ends with `.note.GNU-stack`. The trailing `;...` comments are the expected instruction bytes, so the file doubles as source and encoding oracle.

Important symbols/configuration:
- `_start` is the only global symbol.
- `.h8300sx` selects the ISA variant under test.
- Size suffixes and operand forms cover register, immediate, memory, memory-to-register, register-to-memory, and memory-to-memory compares.
- Addressing coverage is extensive: `@erN`, `@erN+`, `@-erN`, `@+erN`, `@erN-`, small displacement forms like `@(3:2,er1)` / `@(6:2,er1)` / `@(0xc:2,er1)`, 16-bit and 32-bit displacements, absolute `@...:16` / `@...:32`, and indexed forms via `r2l.b`, `r2.w`, `er2.l`.

Dependencies/integration role:
- Depends on GNU assembler H8 syntax and the GDB/binutils disassembler test harness interpreting the source plus expected encodings.
- Serves as a regression matrix for operand decoding, operand order, width selection, and pretty-printing of H8/300SX compare instructions.

Risks:
- The file is almost entirely hand-enumerated permutations, so copy/paste or comment-byte drift is the main failure mode.
- Coverage is broad but still limited to visible forms; there is no runtime validation of flags or semantics, only encoding/disassembly agreement.
- Minor formatting inconsistencies around spacing make visual review harder.

Study notes:
- The file is organized by operand width, then by source/destination addressing families.
- `cmp.b`/`cmp.w`/`cmp.l` use the same addressing vocabulary, which makes this file useful for spotting encoding prefixes that change only with size.
- Small immediates like `#0x7:3` and small displacements like `3:2` are explicitly tested, suggesting the disassembler must preserve compact literal syntax, not just normalized numeric values.

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t06_ari2.s`

This file is a compact H8/300SX arithmetic-extension test matrix for “arith_2”. It covers `addx`, `subx`, increment/decrement families, decimal adjust (`daa`, `das`), and multiply/divide instructions across signed/unsigned variants and widths. As in the other tests, the right-hand comments are expected machine encodings.

Important symbols/configuration:
- `_start` is the only exported label; `.h8300sx` selects the ISA.
- `addx`/`subx` are tested in `.b`, `.w`, `.l` forms with immediate, register, memory, and selected memory-to-memory patterns.
- `inc`/`dec` and `adds.l`/`subs.l` cover small literal step sizes (`#1`, `#2`, `#4` where applicable).
- Multiply/divide coverage includes `mulxu`, `divxu`, `mulxs`, `divxs`, plus `mulu`, `mulu/u`, `muls`, `muls/u`, `divu`, `divs`.
- Operand-size distinctions are visible in mnemonic suffixes and in whether operands use `rN` or `erN`.

Dependencies/integration role:
- Depends on GAS H8/300SX support and the disassembler testsuite comparing decoded text to the intended forms.
- Acts as a focused regression target for arithmetic mnemonics that are less common than plain `add`/`sub`, especially those with signedness or extended-width naming differences.

Risks:
- Several mnemonics differ only by one character (`mulxu` vs `mulxs`, `mulu` vs `mulu/u`), so disassembler spelling regressions are easy to miss without this file.
- Coverage is intentionally selective for addressing modes; unlike `t05_cmp.s`, it is not a full cross-product for every arithmetic instruction.
- The unusual `/u` spellings are ABI/tooling sensitive because printers and parsers must agree exactly.

Study notes:
- This file is best read as opcode-family coverage rather than addressing-mode coverage.
- `addx`/`subx` show how the same family scales from byte to long word with different prefixes.
- The multiply/divide block is a good reference for signedness naming conventions accepted by the assembler on H8/300SX.

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t07_ari3.s`

This file covers unary arithmetic/data-conversion instructions for H8/300SX: `neg`, `tas`, `extu`, and `exts`. It again defines `_start`, selects `.h8300sx`, and uses comment-side hex encodings as the expected disassembly target.

Important symbols/configuration:
- `_start` and `.h8300sx` are the only structural elements besides the instruction stream.
- `neg.b`, `neg.w`, `neg.l` are tested over register, register-indirect, post/pre increment/decrement, indexed, and absolute memory forms.
- `tas` appears once as `tas @er1`, indicating this file also validates singleton mnemonics, not just matrices.
- `extu.w`, `extu.l`, `exts.w`, `exts.l` are tested on registers and the same rich memory-addressing set.
- The visible `extu.l #2,...` and `exts.l #2,...` forms are notable: the assembler/disassembler must preserve that immediate-like qualifier exactly.

Dependencies/integration role:
- Depends on the same assembler/disassembler path as the rest of `gdb.disasm`.
- Complements the broader arithmetic files by testing unary operations and sign/zero-extension spellings, which are easy places for printer regressions.

Risks:
- `extu`/`exts` forms are visually similar and rely on exact suffix and immediate-qualifier rendering.
- `tas` has only one instance here, so it validates presence/encoding but not operand-matrix breadth.
- Because the file is encoding-driven, it does not verify architectural side effects such as flags or atomicity expectations.

Study notes:
- The file mirrors the addressing progression used elsewhere in the testsuite, making it useful for comparing how unary opcodes reuse the same EA encoding families.
- Absolute byte-address form `@0xffffff12:8` is included for `neg.b`, which is a useful reminder that 8-bit absolute notation is part of the syntax surface being tested.
- The long-form encodings visibly introduce extra prefixes; those prefixes are often the first thing to check when a disassembly regression appears.

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t08_or.s`

This is a large logical-operation disassembly matrix for `or`, covering byte, word, and long sizes across immediate, register, memory, indexed, absolute, and memory-to-memory forms. It follows the same test pattern: `_start`, `.h8300sx`, exhaustive operand permutations, and comment-side expected bytes.

Important symbols/configuration:
- `_start` is the only symbol; `.h8300sx` fixes the architecture.
- `or.b`, `or.w`, `or.l` are each exercised with:
  - immediates to registers and memory,
  - register-to-register and register-to-memory,
  - memory-to-register,
  - memory-to-memory using indirect, pre/post update, indexed, and absolute operands.
- Addressing coverage includes 8-bit absolute byte addresses, 16/32-bit absolutes, 16/32-bit displacements, and index bases `r2l.b`, `r2.w`, `er2.l`.
- Long-size immediate forms show both `#0x12345678:32` and shorter `#0x1234:16` spellings.

Dependencies/integration role:
- Depends on H8 GAS syntax and the GDB/binutils disassembler comparing printed mnemonics and operands against this source.
- Provides broad regression coverage for logical-op formatting and for reuse of the common effective-address decoder across widths.

Risks:
- This file is extremely repetitive; a single bad hex comment or mistyped operand can hide among hundreds of correct lines.
- `or` shares the same structural matrix as `cmp` and `xor`, so duplicated mistakes across files are plausible.
- The printer must get both mnemonic width and address syntax right; failures can look superficially correct while still differing from the expected canonical form.

Study notes:
- This file is essentially a template for H8 logical instruction encoding coverage.
- Comparing the `or` encodings against `xor` or `cmp` is useful for separating opcode-field changes from shared addressing-mode prefixes.
- Memory-to-memory forms are especially valuable here because many ISAs do not support them; their presence is part of what the H8 disassembler must preserve.

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/t09_xor.s`

This file is the `xor` companion to `t08_or.s`, with the same H8/300SX setup and nearly the same operand matrix, but targeting XOR opcode encodings. It is another disassembler golden file: source text plus expected bytes.

Important symbols/configuration:
- `_start` is the only global label; `.h8300sx` selects the target ISA.
- `xor.b`, `xor.w`, `xor.l` are covered for immediate, register, memory, indexed, absolute, and memory-to-memory forms.
- The same addressing families recur: `@erN`, `@erN+`, `@-erN`, `@+erN`, `@erN-`, `@(disp,size,reg)`-style syntax, indexed `r2l.b` / `r2.w` / `er2.l`, and absolute `:8`, `:16`, `:32`.
- Long immediates are tested in both 32-bit and shorter 16-bit literal spellings.

Dependencies/integration role:
- Depends on the same assembler/disassembler toolchain as the other files.
- Its main value is differential regression coverage: because its structure closely matches `t08_or.s`, unexpected differences in disassembly output are easier to localize to opcode handling rather than operand parsing.

Risks:
- Near-duplication with `t08_or.s` increases maintenance risk: a systematic edit mistake can be copied into both files.
- The workload is comment-driven; if bytes are wrong but internally consistent with a buggy assembler, the file may still mislead reviewers.
- Canonical formatting matters: operand order and displacement rendering must match exactly for the testsuite to stay stable.

Study notes:
- This is a strong file for comparing opcode nibble changes across otherwise identical effective-address encodings.
- Reading it alongside `t08_or.s` helps isolate which byte positions are opcode-specific versus address-mode-specific.
- The test is about textual/encoding fidelity, not logical XOR behavior at runtime.
