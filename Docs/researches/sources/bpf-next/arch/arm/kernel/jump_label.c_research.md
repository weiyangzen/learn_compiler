# Research: sources/bpf-next/arch/arm/kernel/jump_label.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/jump_label.c`
- Purpose: ARM implementation of static key/jump label instruction transformation.
- Important symbols/config: `__arch_jump_label_transform()`, public `arch_jump_label_transform()`.
- Dependencies: generic jump-label metadata, branch/nop generation from `asm/insn.h`, text patching APIs.
- Integration role: rewrites a site to either a branch to `entry->target` or a NOP, using early or runtime patching paths.
- Risks: correctness depends on branch reachability and patch-text synchronization guarantees.
- Study notes: the `is_static` split chooses between early boot patching (`__patch_text_early`) and stopped-machine runtime patching (`patch_text`).
