# Research: sources/bpf-next/drivers/crypto/caam/caamalg_desc.h

Source group: `group-001225-2bb1eb6fef90`
Grouped report: `Docs/researches/groups/group-001225-2bb1eb6fef90_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamalg_desc.h`

Purpose: public descriptor-builder interface and descriptor size bookkeeping for the CAAM algorithm layer.

Important symbols/configuration:
- Length macros such as `DESC_AEAD_*`, `DESC_QI_*`, `DESC_GCM_*`, `DESC_RFC4106_*`, `DESC_RFC4543_*`, `DESC_SKCIPHER_*` define expected descriptor word budgets in `CAAM_CMD_SZ` units.
- `DESC_AEAD_CTR_RFC3686_LEN` accounts for extra nonce/counter setup when RFC3686 is used.
- `KEYMOD` is the fixed modifier string for protected blob decapsulation.
- Declares all exported builders from `caamalg_desc.c`, split into shared descriptors and job descriptors.

Dependencies:
- Assumes CAAM command sizing macros/types are available before inclusion.
- Used by code that sizes descriptor buffers and runs `desc_inline_query()`.

Integration role:
- This header is the contract between descriptor construction and higher-level driver code such as the QI backend.
- Its size macros directly feed stack/array sizing and inline-key feasibility decisions; e.g. QI code derives `DESC_MAX_USED_BYTES` from `DESC_QI_AEAD_GIVENC_LEN`.

Risks:
- These constants must stay synchronized with the actual instruction counts in `caamalg_desc.c`; drift causes undersized buffers or incorrect inline-query decisions.
- `KEYMOD` is effectively protocol ABI for protected-key blob handling; changing it would break compatibility.

Study notes:
- Treat the macros as capacity planning metadata for descriptor emission.
- The QI-specific lengths are especially important because hardware descriptor buffers are size-limited.
