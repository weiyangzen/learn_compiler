# Research: sources/bpf-next/arch/arc/kernel/jump_label.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/jump_label.c`
This file implements ARC static key patching by generating either a 32-bit NOP (`arc_gen_nop()`) or a branch (`arc_gen_branch()`) and atomically overwriting the instruction in `arch_jump_label_transform()`. It validates cache-line alignment for safe atomic patching and flushes I-cache afterward. Optional self-tests under `CONFIG_ARC_DBG_JUMP_LABEL` verify branch encoding against known cases. Risk: instruction encoding and patch atomicity are architecture-critical; bad offsets or crossing cache lines can crash kernel text execution.
