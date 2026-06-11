# Research: sources/bpf-next/arch/microblaze/include/asm/switch_to.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/switch_to.h`
Purpose: task context-switch hook. It declares `_switch_to()` and defines the `switch_to(prev, next, last)` macro around thread_info pointers. This is a narrow but essential scheduler ABI point.
