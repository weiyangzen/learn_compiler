# Research: sources/bpf-next/drivers/s390/cio/airq.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/cio/airq.c`
- Purpose: adapter-interrupt registration/dispatch plus generic interrupt-vector allocation utilities.
- Important symbols/config: `register_adapter_interrupt()` / `unregister_adapter_interrupt()`, per-ISC RCU-protected `airq_lists[]`, interrupt entry `do_airq_interrupt()`, and `airq_iv_*()` helpers for vector creation, allocation, freeing, and scanning.
- Dependencies/integration/risks/study notes: depends on ISC registration, thin interrupts, CIO DMA allocators, and a DMA pool for cacheline-sized vectors; handler dispatch is “poll vector bits then call handler” rather than one-handler-per-interrupt. Visible risk: `airq_iv_create()` reuses `size` for multiple allocations, so failure cleanup after later allocations deserves careful review for freeing the DMA vector with the original size.
