# Research: sources/bpf-next/drivers/dma/amd/qdma/qdma.h

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

## `sources/bpf-next/drivers/dma/amd/qdma/qdma.h`
- Purpose: shared hardware/driver definition header for the AMD QDMA driver, including register-field enums, descriptor formats, queue/device state, and constants that shape the MMIO/context ABI.
- Important symbols/configuration:
  - Register abstractions: `enum qdma_reg_fields`, `enum qdma_regs`, `struct qdma_reg_field`, `struct qdma_reg`.
  - Queue/context enums: `enum qdma_ctxt_type`, `enum qdma_ctxt_cmd`, `enum qdma_desc_size`, `enum qdma_queue_op_mode`.
  - Descriptor ABI: `struct qdma_mm_desc` is packed 32-byte MM descriptor layout.
  - Software state: `struct qdma_mm_vdesc`, `struct qdma_queue`, `struct qdma_intr_ring`, `struct qdma_device`.
  - Defaults: `QDMA_DEFAULT_RING_SIZE`, `QDMA_CTXT_REGMAP_LEN`, `QDMA_INTR_RING_SIZE`, `QDMA_MM_DESC_MAX_LEN`.
  - Interrupt entry bitfields: `QDMA_INTR_MASK_*`.
- Dependencies: `dmaengine`, `regmap`, `platform_device`, and private `../../virt-dma.h`; external register-map arrays are declared but not defined here.
- Integration role: this is effectively the local hardware contract for `qdma.c`; platform glue and register-table definitions elsewhere must match these enums and layouts.
- Risks:
  - Several constants encode hardware assumptions directly, especially ring sizing and interrupt-ring indexing.
  - `idx_mask = ring_size - 2` in users of this header depends on the unusual default ring-size convention.
  - Some struct fields are present for forward use or cross-file consistency, but not all are exercised in the visible implementation.
- Study notes: treat this header as the map for decoding QDMA context images and interrupt ring entries.
