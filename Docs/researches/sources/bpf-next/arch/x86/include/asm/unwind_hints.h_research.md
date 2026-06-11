# Research: sources/bpf-next/arch/x86/include/asm/unwind_hints.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/unwind_hints.h`
Purpose: defines ORC/objtool unwind hints for assembly and limited C use.

Important symbols/configuration: assembler macros include `UNWIND_HINT_END_OF_STACK`, `UNWIND_HINT_ENTRY`, `UNWIND_HINT_REGS`, `UNWIND_HINT_IRET_REGS`, `UNWIND_HINT_FUNC`, `UNWIND_HINT_SAVE`, and `UNWIND_HINT_RESTORE`. `UNWIND_HINT_REGS` maps specific base registers (`%rsp`, `%rbp`, `%rdi`, `%rdx`, `%r10`) to ORC register encodings and chooses full vs partial register-frame types.

Dependencies/integration: depends on `linux/objtool.h` and `orc_types.h`. Used by handwritten assembly so objtool/ORC can reconstruct stacks correctly.

Risks/study notes: unsupported base registers trigger assembler errors, so hint macros encode a strict ABI between entry assembly and the ORC unwinder. The `extra==0` path mutates `sp_offset` by `16*8`, a non-obvious convention worth tracing when reading entry code.
