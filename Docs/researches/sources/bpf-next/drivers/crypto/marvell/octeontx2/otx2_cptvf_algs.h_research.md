# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.h

Source group: `group-001246-6d3d3aec5843`
Grouped report: `Docs/researches/groups/group-001246-6d3d3aec5843_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.h`
Purpose: shared crypto datapath definitions for VF algorithms.

Important symbols/configuration: request-type enum, major opcodes, cipher/MAC/key-length enums, hardware FC context layouts (`otx2_cpt_encr_ctrl`, `otx2_cpt_fc_ctx`), per-transform contexts `otx2_cpt_enc_ctx` / `otx2_cpt_aead_ctx`, per-request context `otx2_cpt_req_ctx`, and algorithm registration prototypes.

Dependencies: crypto headers, common CPT types, and CN10K errata-context support.

Integration role: this header defines the exact software context blobs copied into CPT requests by `otx2_cptvf_algs.c`, and the per-request state preserved until completion.

Risks: bitfield layout in `union otx2_cpt_encr_ctrl` must match hardware expectations; key buffers are fixed-size and shared across modes; request context embeds fallback request structs, so reqsize calculations in init code are coupled to these definitions.

Study notes: read this before the algorithm implementation to decode how FC contexts, HMAC ipad/opad states, and offset-control words are assembled.
