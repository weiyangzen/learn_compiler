# Research: sources/bpf-next/arch/xtensa/kernel/entry.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/entry.S`
Purpose: central exception, interrupt, syscall, context-switch, hibernation, and fast-path assembly. Key symbols: `user_exception`, `kernel_exception`, `common_exception`, `system_call`, `_switch_to`, `ret_from_fork`, fast syscall handlers, TLB/store fast handlers, debug exception logic. Dependencies: almost every low-level arch header/offset macro. Integration role: this is the Xtensa kernel control-transfer core. Risks/study notes: windowed vs call0 ABI splits, fake-NMI/debug interactions, fixup handlers, and fast paths make it the highest-leverage study target.
