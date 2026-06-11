# Research: sources/bpf-next/arch/arm64/mm/context.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/context.c`
ASID allocator and MM context-switch machinery for user/kernel address spaces. It manages generation rollover, reserved/pinned ASIDs, TLB flush deferral, TTBR programming (`cpu_do_switch_mm()`), KPTI pairing rules, and exposed pin/unpin helpers; this is the MM analogue to KVM’s VMID allocator. Major risks are concurrency/memory-ordering during rollover and the interaction among KPTI, pinned ASIDs, and CnP/PAN features; study `new_context()`, `check_and_switch_context()`, and `arm64_mm_context_get()/put()` together.
