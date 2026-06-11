# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.h

Source group: `group-002436-3410837b6fdc`
Grouped report: `Docs/researches/groups/group-002436-3410837b6fdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.h`
- Purpose: declares the SMT table model and public API.
- Important symbols/configuration: state enum `SMT_STATE_SWITCHING`/`SMT_STATE_UNUSED`/`SMT_STATE_ERROR`; fixed `SMT_SIZE` of 256; `struct smt_entry` stores `idx`, `pfvf`, `src_mac`, `refcnt`, and a per-entry spinlock; `struct smt_data` owns a table-wide `rwlock_t` plus a flexible array `smtab[] __counted_by(smt_size)`.
- Dependencies/integration: lightweight header used by `smt.c` and likely filter/switching code elsewhere; forward-declares `struct adapter` and `struct cpl_smt_write_rpl`.
- Risks: `refcnt` is plain `int`, so callers must respect the entry lock discipline; state model is intentionally minimal and does not expose richer firmware programming states.
- Study notes: useful to read before `smt.c` because it makes the lock layering clear: table selection under `rwlock_t`, entry mutation under `spinlock_t`.
