# Research: sources/binutils-gdb/bfd/cpu-iamcu.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-iamcu.c`
Purpose: defines Intel MCU (`iamcu`) arch entries, reusing i386 short-NOP fill behavior. Important symbols: `bfd_iamcu_arch`, `bfd_iamcu_arch_intel_syntax`, and external dependency `bfd_arch_i386_short_nop_fill`. Dependencies/integration: structurally similar to x86 family but uses `bfd_arch_iamcu`. Risks/study notes: it hardcodes `true` in the macro for both entries, so “default” semantics rely on scan behavior/order rather than only one default flag.
