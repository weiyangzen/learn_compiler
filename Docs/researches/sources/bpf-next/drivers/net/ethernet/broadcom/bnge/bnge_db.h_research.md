# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_db.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_db.h`
- Small doorbell-format header for BNGE, defining the 64-bit doorbell bit layout and the per-doorbell descriptor structure.
- Important symbols are the `DBR_*` shift/type constants, `struct bnge_db_info`, and helper macros `DB_EPOCH` and `DB_RING_IDX`, which combine producer index and epoch/toggle semantics into hardware doorbell values.
- Depends on callers using `bnge_db_write()` from `bnge.h`. Integration role is low-level ABI glue between queue state and MMIO doorbell writes.
- Risks/study notes: correctness depends on masks/shifts matching hardware exactly; there is no validation in the macros, so ring index overflow or wrong `db_epoch_mask` setup will silently generate bad doorbells.
