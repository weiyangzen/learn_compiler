# Research: sources/bpf-next/arch/nios2/include/asm/entry.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/entry.h`
- Purpose/integration: assembly macros for saving/restoring full interrupt frames and switch stacks on Nios II.
- Key symbols/deps: `SAVE_ALL`, `RESTORE_ALL`, `SAVE_SWITCH_STACK`, and `RESTORE_SWITCH_STACK`; uses `estatus` to detect user vs supervisor entry and may switch to the current task’s kernel stack.
- Study notes: `SAVE_ALL` stores both `orig_r2` and `orig_r7`, preserving syscall context.
