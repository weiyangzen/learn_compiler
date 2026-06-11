# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_masks.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma0_core_masks.h`
- Purpose: auto-generated bit masks and shifts for the Gaudi `DMA0_CORE` block.
- Important symbols/configuration: engine enable/halt/flush (`DMA0_CORE_CFG_*`), source/destination base and tensor-size/stride fields, `DMA0_CORE_COMMIT_*` flags for transpose/dtype/lin/memset/compress/decompress/context ID, protection/security properties (`PROT`, `SECURE_PROPS`, `NON_SECURE_PROPS`), rate limiting, error configuration/cause, and debug/status fields.
- Dependencies: meant to be used with `dma0_core_regs.h` offsets; several fields split 64-bit addresses across LO/HI registers.
- Integration role: this is the encoding layer for building DMA transactions and interpreting core status/errors from MMIO reads/writes.
- Risks: some registers multiplex unrelated fields into the same word, notably `DMA0_CORE_DST_BASE_HI` carrying both upper address bits and `CTX_ID_HI`; callers must avoid clobbering unrelated bits. The many 32-bit “VAL” masks also mean width checking is entirely external.
- Study notes: `COMMIT` is the central control word for dispatch semantics; `ERR_CAUSE` distinguishes HBW/LBW and descriptor-overflow failures; `DBG_STS` exposes queue fullness/emptiness signals useful when diagnosing stalls.
