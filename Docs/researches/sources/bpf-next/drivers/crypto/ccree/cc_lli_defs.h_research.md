# Research: sources/bpf-next/drivers/crypto/ccree/cc_lli_defs.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_lli_defs.h`
- Purpose: linked-list-item layout definitions for MLLI/DLLI tables and small helpers for writing LLI entries.
- Important symbols: `DLLI_SIZE_BIT_SIZE` mirrors the 24-bit DIN size field width; `CC_MAX_MLLI_ENTRY_SIZE` caps one MLLI entry at 64 KiB minus one; `LLI_ENTRY_WORD_SIZE` / `LLI_ENTRY_BYTE_SIZE` define the 8-byte entry format.
- Helpers: `cc_lli_set_addr()` writes the low 32 bits and, on 64-bit DMA builds, the high 16 bits into word 1; `cc_lli_set_size()` writes the 16-bit size field.
- Integration role: this is the encoding layer for scatter/gather tables that `cc_hash.c` can trigger indirectly via `cc_set_desc()` when `data_dma_buf_type` is MLLI.
- Risks: entry size is only 16 bits, so large buffers must already be segmented by higher layers. The header visibly relies on `GENMASK`/`FIELD_PREP` being available from include context rather than including the bitfield header itself.
- Study notes: the address/size split explains why `CC_MAX_MLLI_ENTRY_SIZE` is smaller than the main descriptor DIN size limit.
