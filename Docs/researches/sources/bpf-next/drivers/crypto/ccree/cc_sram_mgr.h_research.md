# Research: sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.h`
- Purpose: SRAM manager declarations and constants.
- Important symbols: `CC_CC_SRAM_SIZE` defaulting to 4096 bytes, `NULL_SRAM_ADDR`, and the public APIs `cc_sram_mgr_init()`, `cc_sram_alloc()`, and `cc_set_sram_desc()`.
- Integration role: shared interface for any code that needs stable device SRAM offsets or constant-write descriptors; in this subset, hashing is the main consumer.
- Risks: default SRAM size is compile-time and generic; if a platform’s real SRAM differs, callers depend on other code to override `CC_CC_SRAM_SIZE`.
- Study notes: `NULL_SRAM_ADDR` is `((u32)-1)`, so callers must treat it as an invalid offset, not a pointer.
