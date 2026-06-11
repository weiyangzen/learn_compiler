# Research: sources/bpf-next/arch/arm64/include/asm/stackprotector.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stackprotector.h`
Purpose: boot-time stack-canary setup combined with pointer-auth enablement. `boot_init_stack_canary()` seeds `current->stack_canary`, maybe updates global `__stack_chk_guard`, then initializes/switches/enables kernel PAC. Risk: the comment is strict that it must only run from no-return, always-inlined paths.
