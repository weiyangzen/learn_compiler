# Research: sources/bpf-next/arch/mips/sibyte/bcm1480/smp.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/bcm1480/smp.c`
- Purpose: BCM1480 SMP support built around firmware CPU start/stop and mailbox IPIs.
- Key symbols: mailbox register arrays, `bcm1480_smp_init()`, `bcm1480_send_ipi_single()`, `bcm1480_boot_secondary()`, `bcm1480_smp_setup()`, `bcm1480_smp_ops`, `bcm1480_mailbox_interrupt()`.
- Dependencies/integration: uses CFE (`cfe_cpu_start`, `cfe_cpu_stop`) for CPU lifecycle, programs mailbox registers directly for IPIs, and hands clockevent bring-up to `sb1480_clockevent_init()`.
- Risks/study notes: physical vs logical CPU numbering is mediated by `cpu_logical_map()` and the firmware stop/start API, so CPU-map assumptions should be checked with the generic MIPS SMP layer. Mailbox actions are packed into the upper 16 bits.
