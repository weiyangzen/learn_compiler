# Research: sources/bpf-next/drivers/crypto/marvell/cesa/cesa.h

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/marvell/cesa/cesa.h`
- Purpose: shared register definitions, SRAM layout, descriptor formats, request/context structs, and inline helpers for the Marvell CESA driver.
- Important symbols: register offsets and bitfields for SA/TDMA blocks; documented SRAM layout for cipher and hash operations; `struct mv_cesa_op_ctx`, `struct mv_cesa_tdma_desc`, `struct mv_cesa_engine`, and `struct mv_cesa_req_ops`; helpers like `mv_cesa_adjust_op()`, `mv_cesa_select_engine()`, and TDMA iterator utilities.
- Dependencies: Linux crypto hash/skcipher internals, DMA pool types, and companion `hash.c`/`tdma.c` code declared via prototypes.
- Integration role: common internal ABI across `cesa.c`, `cipher.c`, and the unseen hash/TDMA modules.
- Risks: heavy use of global `cesa_dev` and packed bitfield macros means offset mistakes directly affect hardware programming; `CESA_SA_SRAM_PAYLOAD_SIZE` is computed from global device state, not per-engine state.
- Study notes: the driver distinguishes `CESA_STD_REQ` vs `CESA_DMA_REQ` purely by whether a TDMA chain exists.
