# Research: sources/bpf-next/arch/mips/dec/kn02-irq.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/kn02-irq.c`
Purpose: implements interrupt masking/acking for KN02 CSR-driven interrupts. Key symbols: `cached_kn02_csr`, `kn02_irq_base`, `unmask_kn02_irq`, `mask_kn02_irq`, `ack_kn02_irq`, `kn02_irq_type`, `init_kn02_irqs()`. Dependencies/integration: accesses KN02 CSR MMIO, installs `handle_level_irq` for each KN02 IRQ line, and is used by KN02 board init in `setup.c`. Risks/study: enable bits live in CSR upper half (`+16`), while low bits are status/write-only territory, so stale `cached_kn02_csr` would corrupt control writes.
