# Research: sources/bpf-next/arch/arm64/include/asm/insn.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/insn.h`
Purpose: arm64 instruction classifier/encoder/decoder API plus many exact opcode predicates. Key symbols: large enums for hint/imm/register/branch/load-store/etc. categories, `aarch64_insn_is_*` predicate generators, `aarch64_insn_gen_*` builders, branch-offset extract/set helpers. Depends on `insn-def.h`, types, and out-of-line implementations elsewhere; integrates with ftrace, patching, probing, exception emulation, and static-branch/jump-label rewriting. Risks/study: this is the core machine-code toolbox, and many subsystems rely on these predicates matching encodings exactly.
