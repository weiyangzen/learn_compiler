# Research: sources/bpf-next/arch/alpha/include/asm/core_wildfire.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_wildfire.h`
Purpose: Wildfire multi-QBB topology/register definitions and linear-space I/O mapping. Key symbols: `WILDFIRE_MAX_QBB`, IRQ geometry macros, QBB existence masks, many CSR structs (`wildfire_qsd/qsa/iop/gp/pca/pci`), and `WILDFIRE_*` entity/address macros. Depends on `asm/io_trivial.h`; role is describing Wildfire’s distributed hardware topology so generic code can compute per-QBB/per-hose register addresses. Risks/study: address formation composes inverted QBB bits plus entity selectors, making mistakes easy; many structs are partial (“not complete”).
