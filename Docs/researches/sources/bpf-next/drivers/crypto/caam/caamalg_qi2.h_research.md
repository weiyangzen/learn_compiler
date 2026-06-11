# Research: sources/bpf-next/drivers/crypto/caam/caamalg_qi2.h

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamalg_qi2.h`
Purpose: Shared types/constants for the QI2 DPAA2 CAAM driver.

- Important symbols:
  - `struct dpaa2_caam_priv` is the device-global state: DPSECI versions/attributes, SEC capabilities, congestion memory, MC portal, IOMMU domain, per-CPU state, and debugfs root.
  - `struct dpaa2_caam_priv_per_cpu` holds per-CPU NAPI, request/response FQIDs, DPIO notification/store objects, and backpointer to `priv`.
  - `struct aead_edesc`, `skcipher_edesc`, `ahash_edesc` define the software-owned metadata paired with DMA-mapped SG tables.
  - `struct caam_flc` is the flow context + shared descriptor blob passed to hardware.
  - `struct caam_request` is the transport-facing request object used by `dpaa2_caam_enqueue()`.

- Configuration/constants:
  - `DPAA2_CAAM_STORE_SIZE=16` and `DPAA2_CAAM_NAPI_WEIGHT=512`; the comment makes the weight/store-size coupling explicit.
  - Congestion thresholds are hardcoded in bytes (`128 MiB` entry, `90%` exit).
  - `CAAM_QI_MEMCACHE_SIZE=512` constrains all hot-path edesc allocations.

- Integration role:
  - This header is the ABI between crypto operation builders in `caamalg_qi2.c` and the DPAA2 enqueue/dequeue transport.
  - It also exposes the only exported entry point here: `dpaa2_caam_enqueue()`.

- Risks/study notes:
  - The flexible-array edesc layouts assume callers compute SG/IV sizes exactly.
  - `caam_request` embeds a `skcipher_request fallback_req`, so request-size calculations in callers must account for fallback use.
