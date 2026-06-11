# Research: sources/bpf-next/arch/openrisc/kernel/jump_label.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/jump_label.c`
- Purpose: OpenRISC static-key runtime patching backend.
- Important symbols: `arch_jump_label_transform_queue`, `arch_jump_label_transform_apply`.
- Dependencies/integration: depends on jump-entry helpers, `patch_insn_write`, `OPENRISC_INSN_NOP`, and global CPU sync.
- Risks/study notes: encodes `l.j` as a 26-bit immediate patch and warns on out-of-range offsets; early boot bypasses normal patcher with `copy_to_kernel_nofault`, so cache coherence relies on boot context assumptions.
