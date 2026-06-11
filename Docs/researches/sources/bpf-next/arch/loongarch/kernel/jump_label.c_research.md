# Research: sources/bpf-next/arch/loongarch/kernel/jump_label.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/jump_label.c`
Purpose: static key / jump label text transformation backend. Important symbols are `arch_jump_label_transform_queue()` and `arch_jump_label_transform_apply()`, which write a generated branch or nop and then flush I-cache globally. Dependencies are jump-label core and `larch_insn_gen_b` / `larch_insn_write`. Integration role: arch implementation for deferred static-branch patching. Risk: queued transform does not validate old contents; correctness relies on higher-level jump-label sequencing.
