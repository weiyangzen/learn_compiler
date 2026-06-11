# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cpu.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cpu.h`
Purpose: central BCM63xx SoC description header for CPU IDs, register-set base tables, and logical IRQ tables. Key symbols are `BCMxxxx_CPU_ID`, `enum bcm63xx_regs_set`, `enum bcm63xx_irq`, `__GEN_CPU_REGS_TABLE`, `__GEN_CPU_IRQ_TABLE`, `bcm63xx_regs_base`, and `bcm63xx_irqs`; it depends on Kconfig CPU-selection macros plus `IRQ_INTERNAL_BASE`, and integrates as the address/IRQ indirection layer every BCM63xx device driver uses. Risks/study: many unsupported blocks are encoded as `0xdeadbeef` or `0`, so callers must not touch absent resources; `__bcm63xx_get_cpu_id()` assumes `bcm63xx_cpu_id` matches enabled configs and hits `unreachable()` otherwise.
