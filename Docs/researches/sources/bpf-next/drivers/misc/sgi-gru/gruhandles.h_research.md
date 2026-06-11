# Research: sources/bpf-next/drivers/misc/sgi-gru/gruhandles.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/gruhandles.h`
- Purpose: GRU memory-map constants, handle structure layouts, enum definitions for hardware commands/status/causes, and helper address macros.
- Important symbols: `GRU_*_BASE`, counts like `GRU_NUM_CBE/TFH/CCH`, `struct gru_tlb_fault_map`, `gru_tlb_global_handle`, `gru_tlb_fault_handle`, `gru_context_configuration_handle`, `gru_control_block_extended`, helper macros `GRU_PAGESIZE`, `GRU_SIZEAVAIL`.
- Dependencies: architectural constants from `gru.h`; consumed across the GRU implementation.
- Integration role: primary hardware ABI description for mapped GRU handle space.
- Risks: bitfield-packed handle structs are hardware-contract critical. Macros like `TYPE_IS`, `GSEGPOFF`, `GRUBASE`, and address calculators underpin many pointer conversions; misuse would corrupt hardware communication.
- Study notes: `gru_tfh_to_cbe()` shows the fixed relative layout between TFH and CBE regions. Read this together with `gru_instructions.h` to understand control vs fault handles.
