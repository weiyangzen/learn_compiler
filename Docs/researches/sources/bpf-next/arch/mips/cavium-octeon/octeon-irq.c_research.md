# Research: sources/bpf-next/arch/mips/cavium-octeon/octeon-irq.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-irq.c`
- Purpose: full Octeon interrupt-controller stack for CIU, CIU2, CIU3, GPIO-backed IRQs, mailbox IPIs, watchdog IRQs, chained CIB blocks, and MIPS core interrupt lines.
- Important symbols: per-controller init paths `octeon_irq_init_ciu`, `octeon_irq_init_ciu2`, `octeon_irq_init_ciu3`, `octeon_irq_init_gpio`, `octeon_irq_init_cib`; dispatchers `plat_irq_dispatch`, `octeon_irq_ip{2,3,4}_*`; exported `octeon_irq_get_block_domain`.
- Dependencies/config: deep use of Linux IRQ domain/chip infrastructure, SMP affinity APIs, DT parsing (`of_irq_init`, `irq_domain_*`), per-CPU mirror masks/spinlocks, and Octeon CSR blocks for CIU/CIU2/CIU3.
- Integration role: this is the central IRQ topology glue for Octeon SoCs, mapping hardware interrupt sources to Linux virqs and routing IP2/IP3/IP4 exceptions into the right controller backend.
- Risks: model-specific branches are extensive; affinity semantics differ between CIU versions; many paths assume one enabled target CPU at a time; bad DT descriptions or wrong line/bit mappings will silently break delivery.
- Study notes: pay attention to the split between legacy CIU mirror-register management and newer W1S/W1C lockless flows; CIU3 adds per-major-block domains and mailbox interrupt synthesis per local core.
