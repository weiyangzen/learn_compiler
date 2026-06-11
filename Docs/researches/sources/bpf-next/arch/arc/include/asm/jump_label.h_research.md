# Research: sources/bpf-next/arch/arc/include/asm/jump_label.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/jump_label.h`
ARC static key patching definitions. It fixes `JUMP_LABEL_NOP_SIZE=4`, emits aligned patch sites and `__jump_table` entries via `asm goto`, and defines 32-bit `jump_entry` fields. Integration role is arch support for jump labels/static branches. Risk: comments note current `.balign 4` is stricter than necessary and wastes NOP padding.
