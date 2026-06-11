# Research: sources/bpf-next/drivers/crypto/nx/nx-aes-ccm.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-aes-ccm.c`
Purpose: NX-backed AEAD CCM and RFC4309-CCM implementations. Important symbols: key/authsize setters, CCM formatting helpers `set_msg_len()`, `crypto_ccm_check_iv()`, `generate_b0()`, large `generate_pat()` AAD pre-processing path, and encrypt/decrypt loops `ccm_nx_encrypt()/decrypt()` that maintain continuation state across partial hardware calls; exports `nx_ccm_aes_alg` and `nx_ccm4309_aes_alg`. Dependencies/integration: uses both primary and secondary CPBs (`csbcpb`, `csbcpb_aead`), scatterlist helpers, and per-request `nx_gcm_rctx`/private nonce storage from `nx.h`. Risks/study notes: only AES-128 is accepted here; AAD handling has three distinct size regimes with different buffer layouts; auth-tag verification uses `crypto_memneq`; RFC4309 mode strips/embeds a 3-byte nonce from the key and 8-byte IV/AAD conventions from the request.
