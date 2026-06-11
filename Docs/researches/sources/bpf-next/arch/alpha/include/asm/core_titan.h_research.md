# Research: sources/bpf-next/arch/alpha/include/asm/core_titan.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_titan.h`
Purpose: TITAN/Privateer chipset register definitions, error-bit unions, and linear-space I/O hookup. Key symbols: `titan_cchip/dchip/pachip`, `TITAN_*` base macros, `TPAchipWSBA/PCTL/SERR/PERR/AGPERR`, `TITAN_agp`, `TITAN_bootcpu`. Depends on `asm/io_trivial.h` plus external `titan_ioportmap/ioremap/iounmap/is_mmio`; role is exposing chipset CSR layout while leaving most access policy to out-of-line code. Risks/study: many unions encode hardware bitfields directly, hose numbering folds PCI and AGP ports together, and `TITAN_DAC_OFFSET` is marked as an unconfirmed guess.
