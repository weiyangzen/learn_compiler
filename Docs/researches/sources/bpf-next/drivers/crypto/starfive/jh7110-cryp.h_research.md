# Research: sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.h

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.h`
- Purpose: shared internal header for StarFive crypto subdrivers, defining register offsets, CSR bitfields, shared device/context/request structs, and exported registration helpers.
- Important symbols: `union starfive_aes_csr`, `union starfive_hash_csr`, and `union starfive_pka_cacr/casr` expose register field layouts; `struct starfive_cryp_dev` is the per-device runtime state shared across algorithm families; `struct starfive_cryp_ctx` stores per-transform key/fallback state; `struct starfive_cryp_request_ctx` is the per-request scratch area.
- Configuration/constants: hardware mode values for AES, hash algorithm selectors, DMA register offsets, message buffer sizes, and RSA max key size are centralized here.
- Dependencies: Linux crypto hash/AES types, scatterwalk, DMAengine, IRQ types, and alignment helpers.
- Integration role: common contract used by `jh7110-cryp.c` and algorithm implementations. It also publishes `starfive_hash_register_algs()`, `starfive_rsa_register_algs()`, and AES register/unregister hooks.
- Risks: `struct starfive_cryp_request_ctx` embeds an `ahash_request` at the end and is reused across algorithm types, so reqsize calculations must remain consistent; many fields are multiplexed through unions, which keeps state compact but increases coupling between subdrivers.
- Study notes: this header is necessary to decode the AES code’s CSR writes and the shared `cryp` state machine; it also makes clear that hash/RSA support lives alongside AES in one hardware block.
