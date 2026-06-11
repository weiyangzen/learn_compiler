# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.h

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.h`
Local definitions for the inline IPsec module.

- Declares module identity strings and the per-device ULD context `ipsec_uld_ctx`.
- Defines the wire/work-request layout helpers `chcr_ipsec_req` and `chcr_ipsec_wr`, embedding ULP TX, immediate subcommand, secure CPL, and key context.
- `chcr_ipsec_aadiv` models the extra AAD/IV payload used for ESN handling.
- `ipsec_sa_entry` is the per-SA cached software context: HMAC control, ESN flag, key-context header, salt, encryption key material, and computed key-context length.
- Depends on cxgb4/t4/chcr headers for hardware message structs and crypto constants like `MAX_SALT` and `AES_MAX_KEY_SIZE`.
- Integration role: shared private ABI between `chcr_ipsec.c` helpers and the underlying Chelsio crypto message format.
- Risk: field packing and buffer sizing must stay aligned with hardware expectations; `key[2 * AES_MAX_KEY_SIZE]` assumes enough room for padded key plus GHASH state.
- Study notes: read this before `chcr_ipsec.c` to understand what parts of the work request are locally composed versus inherited from common headers.
