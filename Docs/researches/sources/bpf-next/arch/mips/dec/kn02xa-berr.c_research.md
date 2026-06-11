# Research: sources/bpf-next/arch/mips/dec/kn02xa-berr.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/kn02xa-berr.c`
Purpose: bus error backend for KN02-BA/CA and KN04 derivatives with parity logic. Key symbols: `dec_kn02xa_be_ack()`, `dec_kn02xa_be_backend()`, `dec_kn02xa_be_handler()`, `dec_kn02xa_be_interrupt()`, `dec_kn02xa_be_init()`, `KN02XA_MER/EAR`, `lanestat`. Dependencies/integration: uses MER/EAR/MMIO registers, ratelimited logging, and optional KN04 mainboard CSR enable via `current_cpu_type() == CPU_R4000SC`; registered from DEC setup as both BE exception handler and IRQ handler. Risks/study: backend assumes CPU-originated errors (“No DMA errors?” comment); address classification uses a hard 256MB split between memory and TC/I/O.
