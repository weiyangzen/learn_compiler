# Research: sources/bpf-next/arch/mips/include/asm/bcache.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/bcache.h`
Purpose: abstraction for board-level secondary cache controls. Key symbols: `struct bcache_ops`, `bc_enable/disable`, `bc_wback_inv`, `bc_prefetch_*`, `indy_sc_init()`. Dependencies/integration: real operations exist only under `CONFIG_BOARD_SCACHE`; otherwise macros become no-ops and callers can remain generic. Study note: ARC PROM support explicitly uses these hooks around firmware calls.
