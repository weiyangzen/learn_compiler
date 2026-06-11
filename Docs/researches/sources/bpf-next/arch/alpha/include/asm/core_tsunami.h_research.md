# Research: sources/bpf-next/arch/alpha/include/asm/core_tsunami.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_tsunami.h`
Purpose: TSUNAMI/TYPHOON chipset register map and linear PCI memory/I/O definitions. Key symbols: `tsunami_cchip/dchip/pchip`, `TPchipPERROR/WSBA/PCTL/PERRMASK`, `TSUNAMI_*` hose/space macros, `TSUNAMI_bootcpu`. Depends on `asm/io_trivial.h` and external `tsunami_ioportmap/ioremap`; role is the EV6-class machine backend for `asm/io.h`. Risks/study: `tsunami_is_mmio()` is a pure address-bit heuristic, and hardware error unions are tightly coupled to spec bit positions.
