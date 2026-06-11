# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_common_defs.h

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_common_defs.h`
- Purpose: tiny shared ABI header for ENA common memory-address representation and spec version constants.
- Important symbols: `ENA_COMMON_SPEC_VERSION_MAJOR/MINOR`, `struct ena_common_mem_addr`.
- Dependencies: none beyond basic integer types brought in by includers.
- Integration role: the 48-bit DMA address structure is embedded throughout ENA admin commands.
- Risks: the comment notes 48-bit addressing; callers must validate device DMA width before populating this structure.
- Study notes: small but foundational; `ena_com_mem_addr_set()` in `ena_com.c` is the main helper that writes this type.
