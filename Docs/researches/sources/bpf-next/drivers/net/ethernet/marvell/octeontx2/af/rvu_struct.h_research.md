# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_struct.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_struct.h`
- Purpose: shared hardware/firmware ABI definitions for RVU AF: block IDs, interrupt vector enums, admin queue opcodes/completion codes, and packed queue/context layouts for NPA/NIX.
- Important symbols: block enums (`enum rvu_block_addr_e`, `enum rvu_block_type_e`), admin queue enums (`npa_aq_*`, `nix_aq_*`), context structs like `npa_aura_s`, `npa_pool_s`, `nix_cq_ctx_s`, `nix_rq_ctx_s`, `nix_sq_ctx_s`, CN10K-specific `nix_cn10k_rq_ctx_s`/`nix_cn10k_sq_ctx_s`, plus stats/vtag enums used by mailbox handlers.
- Dependencies: raw `u64` bitfields and `static_assert()` on `NIX_MAX_CTX_SIZE`. Code elsewhere must use exactly these layouts when building AQ messages or interpreting context dumps.
- Integration role: this header is the semantic companion to `rvu_reg.h`. Mailbox/admin-queue code on both AF and NIC sides populates these structs to match hardware context RAM formats.
- Risks: bitfield layout is compiler- and ABI-sensitive; kernel builds are consistent, but this is still fragile by design. The structs assume exact 128-byte hardware context sizes and will break if a future silicon revision changes them without adding new variants.
- Study notes: separate legacy vs CN10K context structs matter. Newer silicon adds policing/bandwidth-profile fields in RQ and changes SQ scheduler fields (`smq_rr_weight` vs `smq_rr_quantum`).
