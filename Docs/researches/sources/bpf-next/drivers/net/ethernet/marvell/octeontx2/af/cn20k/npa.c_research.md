# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npa.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npa.c`
- Purpose: CN20K mailbox shim for NPA admin-queue enqueue handling.
- Important symbols: `rvu_mbox_handler_npa_cn20k_aq_enq` forwards casted CN20K request/response structs to `rvu_npa_aq_enq_inst`; it is also `EXPORT_SYMBOL`ed.
- Dependencies/integration/risk: same pattern as `cn20k/nix.c`, but symbol export suggests external linkage beyond this translation unit. Risk is ABI-assumption-by-cast: structure compatibility with generic NPA AQ handlers is essential and only implicitly enforced here.
