# Research: sources/bpf-next/arch/mips/include/asm/stackprotector.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/stackprotector.h`
- Tiny arch glue for GCC stack protector setup on boot: seeds `current->stack_canary` and the global `__stack_chk_guard`.
- Key dependency is `get_random_canary()` plus `current`; the comment notes a MIPS limitation that GCC expects a global guard, so SMP cannot use per-task canaries here.
- Risk/study note: `boot_init_stack_canary()` must stay `__always_inline` and only be called from non-returning boot paths, or compiler/runtime assumptions can break.
