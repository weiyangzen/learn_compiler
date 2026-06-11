# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_mps.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_mps.c`
- Purpose: maintains a software reference table for MPS MAC filter entries so multiple users can share the same hardware MAC filter index and only free it when the last reference disappears.
- Important symbols: `cxgb4_mps_ref_inc()` allocates or bumps `struct mps_entries_ref`; `cxgb4_mps_ref_dec_by_mac()` drops by `(addr, mask)` and returns `-EBUSY` when other users remain; `cxgb4_alloc_mac_filt()` and `cxgb4_free_mac_filt()` wrap `t4_alloc_mac_filt()` / `t4_free_mac_filt()` with refcount tracking; `cxgb4_update_mac_filt()` increments after `cxgb4_change_mac()`.
- Dependencies: adapter-local `mps_ref` list and `mps_ref_lock`; Linux `refcount_t`, list helpers, `ether_addr_equal/copy`; firmware-facing MAC filter helpers from `cxgb4.h`.
- Integration role: this is the guardrail between higher-level MAC programming and finite hardware TCAM/MPS entries; init/cleanup are via `cxgb4_init_mps_ref_entries()` and `cxgb4_free_mps_ref_entries()`.
- Risks: `cxgb4_free_mac_filt()` reports `naddr` rather than actual freed count; allocation rollback frees all requested addresses, so partial success depends on ref logic staying consistent; matching defaults `mask` to all-ones locally, so callers must be consistent about masked vs unmasked entries.
- Study notes: track the dual keying asymmetry carefully: increment is by hardware `idx`, decrement is by `(MAC, mask)`.
