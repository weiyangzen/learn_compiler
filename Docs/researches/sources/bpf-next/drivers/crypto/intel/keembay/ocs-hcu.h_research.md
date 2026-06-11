# Research: sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.h

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.h`
Purpose: shared declarations for the Keem Bay HCU core and backend.

Important symbols/configuration:
- `OCS_HCU_DMA_BIT_MASK` and `OCS_HCU_HW_KEY_LEN`.
- `enum ocs_hcu_algo` values used directly in hardware mode programming.
- Shared structs:
  - `struct ocs_hcu_dev`
  - `struct ocs_hcu_idata`
  - `struct ocs_hcu_hash_ctx`
- Prototypes for IRQ handling, DMA-list APIs, hash/HMAC APIs.

Dependencies:
- DMA API types and SHA-512 digest size constant.

Integration role:
- Defines the internal contract between the Crypto API layer and the MMIO backend.

Risks:
- `struct ocs_hcu_idata.digest` is always `SHA512_DIGEST_SIZE`, so smaller algorithms carry oversized buffers by design.

Study notes:
- The header is intentionally backend-oriented, not a public UAPI surface.
