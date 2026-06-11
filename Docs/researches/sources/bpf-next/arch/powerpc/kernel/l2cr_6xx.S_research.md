# Research: sources/bpf-next/arch/powerpc/kernel/l2cr_6xx.S

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/l2cr_6xx.S`
Purpose: low-level cache-control routines for classic 6xx/7xx/74xx-era CPUs, including safe enable/disable/invalidate sequences for L2/L3 and L1 flush/invalidate helpers.

Important symbols/configuration: `_set_L2CR` flushes old contents if enabled, globally invalidates, then optionally re-enables L2 with errata workarounds; `_set_L3CR` does analogous work for 745x L3; `__flush_disable_L1` and `__inval_enable_L1` manage L1 caches. CPU feature fixup sections gate availability and model-specific behavior such as 7450 prefetch quirks.

Dependencies/integration: uses SPR accesses (`L2CR`, `L3CR`, `HID0`, `MSSCR0`), feature-fixup macros, and real-mode/interrupt masking assumptions from early platform code.

Risks: highly hardware-specific and sensitive to errata; comments explicitly call out assumptions about cache sizes, invalidation semantics, and DPM/prefetch bugs; these routines disable interrupts and manipulate relocation state indirectly through cache-affecting operations.

Study notes: treat this as archival/platform bring-up code for older CPUs; the comments are part of the spec here and explain why the order is so rigid.
