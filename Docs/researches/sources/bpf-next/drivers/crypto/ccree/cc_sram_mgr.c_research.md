# Research: sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.c

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_sram_mgr.c`
- Purpose: tiny SRAM allocator plus helper to build descriptor sequences that write constants into device SRAM.
- Important symbols: `cc_sram_mgr_init()` sets the initial free offset, using `HOST_SEP_SRAM_THRESHOLD` on older hardware and zero on newer revisions. `cc_sram_alloc()` is a bump allocator with 4-byte alignment checks. `cc_set_sram_desc()` emits BYPASS descriptors that write 32-bit constants into SRAM.
- Integration role: `cc_hash_alloc()` uses this allocator to reserve space for digest-length and larval-digest constants, then `cc_init_hash_sram()` uses `cc_set_sram_desc()` + `send_request_init()` to populate SRAM.
- Dependencies: relies on register helpers, `cc_hw_desc` helpers, and driver-maintained `sram_free_offset`.
- Risks: allocator is monotonic and has no free path; correctness depends on one-time startup sizing. The SRAM size limit is global and fixed elsewhere.
- Study notes: the older-hardware threshold read explains why SRAM layout logic is revision-sensitive.
