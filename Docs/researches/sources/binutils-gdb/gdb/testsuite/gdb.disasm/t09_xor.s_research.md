# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/t09_xor.s

Source group: `group-000381-c428cab5f76c`
Grouped report: `Docs/researches/groups/group-000381-c428cab5f76c_research.md`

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
