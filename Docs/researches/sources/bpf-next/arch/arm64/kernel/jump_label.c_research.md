# Research: sources/bpf-next/arch/arm64/kernel/jump_label.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/jump_label.c`
Purpose: arm64 static key/jump label patching backend. Important symbols are `arch_jump_label_transform_queue()` and `arch_jump_label_transform_apply()`. Dependencies are AArch64 branch/NOP generation, text patching without sync, and global CPU synchronization via `kick_all_cpus_sync()`. Integration role: it converts generic jump-label state flips into patched branches in executable text. Risks are low but there is no explicit error handling around `aarch64_insn_patch_text_nosync()`, so failures are effectively ignored here. Study notes: queue/apply split matches generic jump-label batching.
