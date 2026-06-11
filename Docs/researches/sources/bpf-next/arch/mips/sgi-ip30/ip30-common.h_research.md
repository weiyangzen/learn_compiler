# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-common.h

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-common.h`
- Purpose: shared constants and prototypes for IP30.
- Key symbols: `IP30_POWER_IRQ`, HEART interrupt numbers (`IP30_HEART_L0_IRQ` … `IP30_HEART_ERR_IRQ`), and declarations for IPI/SMP init.
- Dependencies/integration: included by the IRQ, setup, and SMP code to keep IRQ numbering consistent.
- Risks/study notes: header only.
