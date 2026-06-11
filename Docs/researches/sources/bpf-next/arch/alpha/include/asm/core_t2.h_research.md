# Research: sources/bpf-next/arch/alpha/include/asm/core_t2.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_t2.h`
Purpose: T2/SABLE core-logic register map, machine-check frame layouts, and sparse I/O/MMIO accessors. Key symbols: `T2_*` address/CSR macros, many `el_t2_*` logout structs, `t2_read*`/`write*`, `IOPORT` macro-generated `t2_ioread*`/`iowrite*`. Depends on `asm/io.h` HAE helpers, `asm/io_trivial.h`, and Alpha barrier/compiler intrinsics. Risks/study: even 32-bit MMIO uses sparse space, `T2_ONE_HAE_WINDOW` changes address handling, and the error-frame structs are ABI-like and layout sensitive.
