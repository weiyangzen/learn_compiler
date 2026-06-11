# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/switch_context.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/switch_context.h`
- Purpose: ABI v2 task-switch saved-register layout.
- Key symbols: `struct switch_stack`; includes optional HILO/`cr14` save area, then `r4-r11`, `r15-r17`, `r26-r30`.
- Dependencies/integration: must match `SAVE_SWITCH_STACK`/`RESTORE_SWITCH_STACK`.
- Risks: optional prefix fields under `CONFIG_CPU_HAS_HILO` make layout config-sensitive.
- Study notes: the struct documents exactly which regs are callee-saved across task switches.
