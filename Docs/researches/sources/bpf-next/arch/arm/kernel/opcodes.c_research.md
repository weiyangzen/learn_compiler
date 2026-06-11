# Research: sources/bpf-next/arch/arm/kernel/opcodes.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/opcodes.c`
- Purpose: evaluates ARM condition codes against PSR flags.
- Important symbols/config: `cc_map[]`, exported `arm_check_condition()`, special handling of unconditional/NV space.
- Dependencies: opcode/PSR bit layout from `asm/opcodes.h`.
- Integration role: utility for instruction emulation/decoding paths that need to know whether a conditional opcode would execute.
- Risks: callers must distinguish “pass” from “unconditional”; using the wrong predicate can mis-handle NV/unconditional space.
- Study notes: lookup is table-driven over NZCV nibble rather than branch-heavy comparisons.
