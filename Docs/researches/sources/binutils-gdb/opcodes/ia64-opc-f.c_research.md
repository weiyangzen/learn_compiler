# Research: sources/binutils-gdb/opcodes/ia64-opc-f.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-f.c`
Purpose: source opcode table for IA-64 floating-point/unit-F instructions.

Important symbols/configuration:
- Macro layer defines FP-specific bitfields (`bF2`, `bF4`, `bSf`, `bQ`, `bTa`, etc.) and constructors for scalar/paired/compare forms.
- `ia64_opcodes_f[]` covers reciprocal/sqrt assist, min/max, boolean FP ops, conversions, FP compares, fused multiply-add/subtract families, extended multiply/add (`xmpy`, `xma`), and predicate-producing FP tests.
- Extensive pseudo-op coverage maps default `.s0` or operand-reversed variants to friendlier mnemonics.
- Flags like `F2_EQ_F3` encode operand-equality constraints for some pseudo forms.

Dependencies:
- `ia64-opc.h` for opcode definitions, operand IDs, and pseudo flags.

Integration role:
- Canonical source for a very large FP mnemonic space that the generator later compresses into base opcodes + completers.

Risks:
- Many apparent duplicates are intentional pseudo aliases; removing them would change assembler/disassembler behavior.
- Commented collisions matter: `fnorm` and `fcvt.xuf` intentionally share encodings.
- Operand order is semantically important for pseudo comparisons like `fpcmp.gt` vs base `fpcmp.lt`.

Study notes:
- Suffix `.s0`..`.s3` is pervasive and later becomes a classic completer case.
- Predicate-generating FP compares mirror the A/I integer compare style: base encodings plus pseudo aliases by swapping predicate outputs or FP operands.
