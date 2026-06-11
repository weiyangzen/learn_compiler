# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.h

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.h`
- Purpose: public XDP declarations and the BNXT-private `xdp_md` wrapper used for RSS hash export.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(bnxt_xdp_locking_key)`, `struct bnxt_xdp_buff`, and prototypes for XDP TX/RX helpers, program setup, skb build helper, and RSS hash extraction.
- Dependencies: ties together generic XDP types with BNXT completion records (`struct rx_cmp`, `struct rx_cmp_ext`).
- Integration role: allows other BNXT compilation units to invoke XDP attach/RX/TX helpers and exposes the driver-specific context layout that `bnxt_xdp_rx_hash()` expects.
- Risks: `struct bnxt_xdp_buff` is cast from `xdp_md`-style context in `bnxt_xdp_rx_hash()`, so callers must pass the exact BNXT wrapper, not a generic `xdp_buff`.
- Study notes: this header is small, but it documents the cross-file contract that BNXT uses to attach completion metadata to XDP processing.
