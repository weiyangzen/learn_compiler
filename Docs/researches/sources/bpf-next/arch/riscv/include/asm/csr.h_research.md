# Research: sources/bpf-next/arch/riscv/include/asm/csr.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/csr.h`
The foundational CSR/status/interrupt/exception constant header plus inline CSR accessors (`csr_read`, `csr_write`, `csr_swap`, set/clear variants). It defines many ABI-visible bitfields and numbers for status, SATP/HGATP, AIA, vector, seed entropy, and mode-dependent aliases (`CSR_STATUS`, `RV_IRQ_*`); any consumer of traps, MMU, timers, virtualization, or feature detection depends on this staying exact.
