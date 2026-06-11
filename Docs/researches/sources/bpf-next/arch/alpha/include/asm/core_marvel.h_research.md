# Research: sources/bpf-next/arch/alpha/include/asm/core_marvel.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_marvel.h`
Purpose: EV7/Marvel IO7 chipset register map and Alpha I/O access glue. Key symbols: `MARVEL_MAX_PIDS`, `MARVEL_NR_IRQS`, `ev7_csrs`, `io7_ioport_csrs`, `io7_port7_csrs`, `IO7_*` address macros, `struct io7{,_port}`. Depends on `asm/compiler.h`, `asm/io_trivial.h`, and external `marvel_ioread8/iowrite8/ioremap`; role is a machine-specific backend for `asm/io.h`. Risks/study: address derivation is bit-encoded and fragile, unions use implementation-defined bitfields, and `marvel_is_ioaddr()`/`marvel_is_mmio()` rely on chipset-specific address tagging.
