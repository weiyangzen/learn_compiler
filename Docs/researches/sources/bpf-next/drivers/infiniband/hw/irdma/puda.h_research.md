# Research: sources/bpf-next/drivers/infiniband/hw/irdma/puda.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/puda.h`
- Purpose: declares PUDA public data structures, constants, enums, and the external API used by the rest of the driver.
- Important symbols:
  - Constants: `IRDMA_IEQ_MPA_FRAMING`, `IRDMA_TCP_OFFSET`, `IRDMA_IPV4_PAD`, `IRDMA_MRK_BLK_SZ`.
  - Resource enums: `enum puda_rsrc_type`, `enum puda_rsrc_complete`.
  - Core structs: `irdma_puda_cmpl_info`, `irdma_puda_send_info`, `irdma_puda_buf`, `irdma_puda_rsrc_info`, `irdma_puda_rsrc`.
- Dependencies:
  - Uses `struct irdma_sc_*` types from the core driver.
  - Exposes hooks into AH creation, CQP create/destroy commands, TCP/IP parsing, CRC handling, and IEQ QP lookup.
- Integration role:
  - Defines the callback contract for ILQ/IEQ receive and transmit completion handlers.
  - Packages all per-resource state: CQ/QP objects, DMA allocations, buffer pool, stats, and IEQ-specific counters.
- Risks:
  - `irdma_puda_buf` mixes two linkage styles: `list_head list` for queueing and `next` for the allocation chain; misuse can corrupt ownership tracking.
  - Bitfields in the send/completion structs are compact but easy to mishandle across hardware generations.
- Study notes:
  - `irdma_puda_rsrc` is the key anchor; most of `puda.c` mutates fields in this struct.
  - `irdma_puda_buf` is both a DMA payload container and the parsed packet metadata carrier.
