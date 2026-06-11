# Research: sources/bpf-next/arch/x86/kernel/jump_label.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/jump_label.c`
- Purpose: x86 backend for static keys/jump labels, converting NOP sites to short/long jumps and back.
- Key symbols/config: `arch_jump_entry_size()`, `__jump_label_patch()`, `__jump_label_transform()`, `arch_jump_label_transform_queue()`, `arch_jump_label_transform_apply()`.
- Dependencies/integration: uses x86 instruction decode, `text_gen_insn()`, `x86_nops[]`, `text_poke_early()`, `smp_text_poke_single()`, and batch text-poke APIs guarded by `text_mutex`.
- Risks/study notes: code verifies expected bytes before patching and `BUG()`s on mismatch, treating unexpected text as corruption; boot path bypasses batching and RO-text constraints by using `text_poke_early()` while `system_state == SYSTEM_BOOTING`.
