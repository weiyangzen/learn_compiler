# Research: sources/bpf-next/include/linux/ulpi/regs.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/ulpi/regs.h`
Purpose: constant register map and bit definitions for ULPI 1.1 PHY programming. Important content is the address space (`ULPI_FUNC_CTRL`, `ULPI_OTG_CTRL`, `ULPI_ACCESS_EXTENDED`, etc.), `ULPI_SET/ULPI_CLR` address helpers, and dense bitfields for function/interface/OTG/carkit/debug registers. Integration role is pure specification encoding for ULPI drivers and controller glue. Study note: this file is all protocol constants; correctness depends on using the right set/clear alias and register-specific masks rather than raw bit literals.
