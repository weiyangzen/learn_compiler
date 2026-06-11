# Research: sources/bpf-next/drivers/crypto/caam/caampkc.h

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caampkc.h`
Purpose: Type definitions and descriptor-construction declarations for the CAAM RSA implementation.

- Important symbols:
  - `enum caam_priv_key_form` documents the three private-key layouts CAAM supports.
  - `struct caam_rsa_key` stores all parsed RSA components plus scratch buffers and lengths.
  - `struct caam_rsa_ctx` is the per-tfm state: parsed key, JR device, and padding DMA address.
  - `struct caam_rsa_req_ctx` stores the possibly fixed-up source SG, per-request edesc, and completion callback.
  - `struct rsa_edesc` is the request-owned buffer carrying SG metadata, PDB union, and job descriptor.

- Integration role:
  - Serves as the internal ABI between `caampkc.c` and RSA descriptor/PDB constructors (`init_rsa_pub_desc`, `init_rsa_priv_f{1,2,3}_desc`).

- Risks/study notes:
  - The comments make clear that `tmp1`/`tmp2` are hardware scratch state, not optional caches.
  - `rsa_edesc` uses a flexible-array `hw_desc[]`; callers must size allocation for descriptor words plus any SG table space exactly.
