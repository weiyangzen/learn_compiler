# Research: sources/bpf-next/tools/objtool/include/objtool/arch.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/arch.h`
- Purpose: Architecture backend interface definition for objtool.
- Important symbols: `enum insn_type`, stack-op enums/structs, and all arch hook prototypes such as `arch_decode_instruction()`, `arch_jump_destination()`, `arch_nop_insn()`, `arch_reloc_size()`, `arch_pc_relative_reloc()`.
- Dependencies: Pulls in generic objtool and CFI types; arch implementations must satisfy this contract.
- Integration role: Defines the narrow ABI between generic validation logic and per-architecture decoding/relocation logic.
- Risks: The generic engine assumes these hooks are semantically consistent. Missing or stubbed hooks, as seen in PowerPC, directly disable or crash feature paths.
- Study notes: `stack_op` is the crucial cross-arch abstraction. Generic stack analysis never decodes raw instructions itself.
