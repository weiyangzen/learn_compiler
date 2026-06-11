# Research: sources/bpf-next/arch/s390/kernel/jump_label.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/jump_label.c`
Purpose: s390 static-branch backend, rewriting `brcl` instructions between nop-form and taken-branch form.

Important symbols/configuration: packed `struct insn { u16 opcode; s32 offset; }`; `jump_label_make_nop()` emits `brcl 0,offset`; `jump_label_make_branch()` emits `brcl 15,offset`; `arch_jump_label_transform*` entry points call `s390_kernel_write()` and `text_poke_sync()`.

Dependencies: generic jump-label metadata (`struct jump_entry`), text patching helpers, module/kernel text write permissions.

Integration role: used by static keys infrastructure for runtime patching in core kernel and modules.

Risks: transform path panics on instruction mismatch via `jump_label_bug`, so stale/corrupted text is treated as fatal; offset calculation assumes s390 branch displacement encoding in halfwords.

Study notes: the backend is compact; the key thing is that “nop” is encoded as a never-taken branch rather than a literal NOP instruction.
