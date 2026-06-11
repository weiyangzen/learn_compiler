# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/struct.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/struct.h`
- Purpose: CN20K hardware context layout definitions for NIX/NPA plus interrupt-vector enums.
- Important symbols/config: `enum rvu_mbox_pf_int_vec_e`, `enum rvu_af_cn20k_int_vec_e`, and the 128-byte context structs `nix_cn20k_sq_ctx_s`, `nix_cn20k_cq_ctx_s`, `nix_cn20k_rq_ctx_s`, `npa_cn20k_aura_s`, `npa_cn20k_pool_s`.
- Dependencies: these types are consumed by CN20K mailbox AQ request/response structs in `mbox.h`.
- Integration role: they define the exact software view of AQ-programmable hardware contexts, so AF mailbox handlers can read/write CN20K contexts without chip-specific casting elsewhere.
- Risks: these are bitfield-heavy hardware ABI structures; compiler layout and endianness must match expectations. The `static_assert` after `struct nix_cn20k_cq_ctx_s` mistakenly checks `sizeof(struct nix_cn20k_sq_ctx_s)` again, so CQ size is not actually asserted there.
- Study notes: the `W0`/`W1` comments are useful anchors when cross-referencing AQ register manuals or debugging context dumps.
