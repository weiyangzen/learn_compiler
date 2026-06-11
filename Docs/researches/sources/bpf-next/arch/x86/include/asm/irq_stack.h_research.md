# Research: sources/bpf-next/arch/x86/include/asm/irq_stack.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/irq_stack.h`
Implements x86_64 interrupt-stack switching macros and conditional wrappers for sysvec/IRQ/softirq execution, with simpler 32-bit direct execution fallbacks. It is performance- and unwind-critical entry code glue; the inline asm constraints and saved-top-of-stack convention are the important study points.
