# Research: sources/bpf-next/arch/xtensa/include/asm/atomic.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/atomic.h`
Purpose: Xtensa atomic integer primitives with three hardware tiers: exclusive-load/store, `S32C1I`, or interrupt-masked fallback.
Key pieces: macro-generated `arch_atomic_{add,sub,and,or,xor}` plus fetch/return variants; fallback disables interrupts to `TOPLEVEL`.
Integration/risk/study: behavior is hardware-config dependent through `XCHAL_HAVE_EXCLUSIVE` and `XCHAL_HAVE_S32C1I`; understanding the fallback’s IRQ-masking assumptions is critical for SMP/latency analysis.
