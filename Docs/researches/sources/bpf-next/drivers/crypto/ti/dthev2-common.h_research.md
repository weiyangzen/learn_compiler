# Research: sources/bpf-next/drivers/crypto/ti/dthev2-common.h

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/ti/dthev2-common.h`
Central shared header for the TI driver: mode enum, per-device `struct dthe_data`, transform context `struct dthe_tfm_ctx`, per-request `struct dthe_aes_req_ctx`, constants like `DTHE_MAX_KEYSIZE`, and public helpers / registration prototypes. It defines the ABI between the common probe layer and the AES implementation, especially the union of fallback handles and the fixed padding/completion fields used by request paths. Study note: the request context only reserves `2 * AES_BLOCK_SIZE` of padding, so all SG-padding logic in the AES/AEAD code is written around that tight assumption.
