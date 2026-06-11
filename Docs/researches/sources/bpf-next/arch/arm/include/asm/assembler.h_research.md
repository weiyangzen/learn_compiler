# Research: sources/bpf-next/arch/arm/include/asm/assembler.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/assembler.h`
Purpose: Central ARM assembly support header providing mode/IRQ/barrier macros, per-CPU/current-task helpers, relocation-aware symbol accessors, user access helpers, and assorted utilities used across ARM assembly sources.

Important symbols/configuration: Endianness byte-shift macros; `ARM_BE8`, `PLD`, `CALGN`; IRQ macros `disable_irq`, `save_and_disable_irqs`, `restore_irqs`; current-task/per-CPU access macros `get_current`, `set_current`, `ldr_this_cpu`; symbol/address helpers `mov_l`, `adr_l`, `ldr_l`, `ldr_va`, `str_va`; SMP altinstruction helpers `ALT_SMP`, `ALT_UP`; utility macros like `ret`, `bug`, `string`, `safe_svcmode_maskall`.

Dependencies/integration: Included by most ARM assembly files; relies on many generated and architecture headers (`ptrace`, `page`, `thread_info`, etc.). It encodes compatibility behavior across ARM ISA levels and ARM vs Thumb2 kernel builds.

Risks/study notes: This is effectively ABI and codegen infrastructure for assembly. Many macros have architecture-version conditionals and strict size assumptions. Misusing `ALT_UP/ALT_SMP`, symbol-relocation helpers, or IRQ-state macros can silently produce invalid low-level code.
