# Research: sources/bpf-next/arch/arm/kernel/fiq.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/fiq.c`
Purpose: generic ARM FIQ ownership/stacking and handler installation framework. Important symbols/config: default owner `fiq_def_op`, `current_fiq`, `set_fiq_handler()`, `claim_fiq()`, `release_fiq()`, `enable_fiq()/disable_fiq()`, and `init_FIQ()`. Dependencies/integration: interacts with vector page memory, `fiqasm.S` register save/restore helpers, and IRQ controller numbering. Risks/study: ownership is stack-like and cooperative; misuse of relinquish/reacquire callbacks can strand the system without the expected FIQ handler.
