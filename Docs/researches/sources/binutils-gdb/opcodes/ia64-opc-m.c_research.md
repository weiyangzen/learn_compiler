# Research: sources/binutils-gdb/opcodes/ia64-opc-m.c

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-m.c`
- Purpose: defines `ia64_opcodes_m[]`, the IA-64 M-unit opcode table for the GNU opcodes library. This is declarative encoding data, not execution logic.
- Important symbols/config:
  - Type shorthands `M0`, `M`, `M2` tag opcode entries with IA-64 instruction subtype.
  - Bitfield builders like `bM`, `bX3`, `bX6a`, `bHint`, `bHlf`, `bHlfa` and masks `m*` encode instruction fields into `ia64_insn`.
  - Composite macros such as `OpX3X6b`, `OpMXX6aHintHlf`, `OpMXX6aHintHlfa`, `OpMXY1X6aHintHlf` generate `(opcode, mask)` pairs for `struct ia64_opcode`.
  - Flags in entries (`PRIV`, `PSEUDO`, `POSTINC`, `FIRST`, `LAST`, `NO_PRED`, `MOD_RRBS`) carry semantic/assembler constraints.
- Dependencies:
  - Relies on [ia64-opc.h] for operand aliases, flag aliases, `bOp/mOp`, and `struct ia64_opcode` shape from `opcode/ia64.h`.
  - Uses many operand ids such as `R1`, `MR3`, `AR_CSD`, `IMMU21`, `TGT25c`, which bind this table to the operand extractor/formatter layer.
- Integration role:
  - Supplies the M-slot side of opcode recognition/assembly data; consumers match textual mnemonics or binary masks against these rows.
  - Encodes many pseudo-op aliases, especially cache-hint/distance spellings like `.nt1` vs `.d1`.
  - Covers system ops, integer and FP loads/stores, post-increment forms, atomic ops (`cmpxchg*`, `xchg*`, `fetchadd*`), and `lfetch*`.
- Risks:
  - Heavy macro indirection makes bit placement mistakes hard to review.
  - Large alias surface means pseudo/non-pseudo collisions are easy to introduce.
  - `#if 0` “saved for reference” blocks preserve old encodings in-source; useful historically, but they add noise and can mislead readers.
  - Table order matters for some consumers; edits can affect priority/lookup behavior indirectly.
- Study notes:
  - Read this as families of encodings: base op macros first, then repeated table patterns.
  - Compare load/store clusters by major opcode (`4`, `5`, `6`, `7`) and by hint/half-field usage.
  - Pseudo entries usually duplicate a real encoding with different spelling or omitted architectural operands.
