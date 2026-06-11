# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/switch_context.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/switch_context.h`
- Purpose: ABI v1 task-switch saved-register layout.
- Key symbols: `struct switch_stack` with `r8-r15`.
- Dependencies/integration: matches assembly `SAVE_SWITCH_STACK`/`RESTORE_SWITCH_STACK`.
- Risks: struct/layout drift would break context switching and unwind/debug paths.
- Study notes: this is a structural ABI, not ordinary C data.
