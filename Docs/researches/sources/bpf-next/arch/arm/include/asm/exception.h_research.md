# Research: sources/bpf-next/arch/arm/include/asm/exception.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/exception.h`
Purpose: minimal annotation bridge for ARM exception-entry functions. It aliases `__exception_irq_entry` to `__irq_entry`. Integration role is marking low-level exception C entry points consistently with generic interrupt annotations. Risk/study: purely declarative.
