# Research: sources/bpf-next/arch/riscv/include/asm/stackprotector.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/stackprotector.h`
Boot-time stack canary initialization. `boot_init_stack_canary()` seeds `current->stack_canary` and, unless per-task canaries are enabled, also updates global `__stack_chk_guard`. Tiny but security-critical; it must only run in non-returning early contexts.
