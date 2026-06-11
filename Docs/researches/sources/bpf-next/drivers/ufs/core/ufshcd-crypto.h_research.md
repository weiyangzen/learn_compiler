# Research: sources/bpf-next/drivers/ufs/core/ufshcd-crypto.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufshcd-crypto.h`
- Purpose: crypto helper inlines used in request preparation and PRDT handling.
- Important symbols: `ufshcd_prepare_lrbp_crypto()`, `ufshcd_prepare_req_desc_hdr_crypto()`, `ufshcd_crypto_fill_prdt()`, `ufshcd_crypto_clear_prdt()`, plus public init/register declarations.
- Dependencies: block request crypto context, `struct ufshcd_lrb`, request descriptor header fields, and vendor op `fill_crypto_prdt`.
- Integration role: per-request glue between blk-crypto metadata and the UFS request/descriptor format.
- Risks: `ufshcd_crypto_clear_prdt()` zeroizes PRDT only for `UFSHCD_QUIRK_KEYS_IN_PRDT`; disabled-config stubs remove all behavior, so request paths must tolerate absent crypto support cleanly.
