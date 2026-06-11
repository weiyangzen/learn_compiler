# Research: sources/bpf-next/arch/mips/dec/kn01-berr.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/kn01-berr.c`
Purpose: KN01 bus/parity error handling for exceptions and asynchronous bus interrupts. Key symbols: `cached_kn01_csr`, `kn01_lock`, `dec_kn01_be_ack()`, `dec_kn01_be_backend()`, `dec_kn01_be_handler()`, `dec_kn01_be_interrupt()`, `dec_kn01_be_init()`, `BARRIER`. Dependencies/integration: touches KN01 CSR/ERRADDR MMIO, decodes load instructions via `union mips_instruction`, probes TLB state for translated addresses, and plugs into `mips_set_be_handler()` plus IRQ registration from `setup.c`. Risks/study: address reconstruction for read faults is heuristic and architecture-sensitive; async interrupt path explicitly notes EPC/RA may be irrelevant; CSR low bits are write-only so the cache must stay authoritative.
