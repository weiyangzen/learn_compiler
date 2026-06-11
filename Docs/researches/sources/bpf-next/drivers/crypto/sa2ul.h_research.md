# Research: sources/bpf-next/drivers/crypto/sa2ul.h

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/sa2ul.h`
- Purpose: shared ABI/config header for SA2UL, defining register bits, engine IDs, context sizes, command-label layout, request context structures, and algorithm identifiers.
- Important symbols: `struct sa_crypto_data` holds device/DMA/context-ID allocation state; `struct sa_ctx_info` stores one security context plus command-label template; `struct sa_tfm_ctx` is the transform-private object used by skcipher/ahash/aead code; `struct sa_cmdl_upd_info` records where request-specific fields must be patched into a command label.
- Configuration constants: `SA_MAX_DATA_SZ` and `SA_UNSAFE_DATA_SZ_MIN/MAX` are critical runtime limits; `SA_MAX_NUM_CTX`, `SA_CTX_*_SZ`, and `SA_MAX_CMDL_WORDS` shape memory allocation and DMA metadata sizes.
- Dependencies: Linux crypto types, SHA/AES block constants, DMA/channel types, and platform-device infrastructure.
- Integration role: this header is effectively the contract between `sa2ul.c` and hardware-facing data structures. The driver relies on these offsets and enums to compose hardware-understood security contexts and PS data.
- Risks: duplicated `SA_CTX_ENC_*` offset defines appear twice; comments describe more capability than the visible `.c` currently uses, so some fields in `sa_cmdl_upd_info` and enums are dormant surface area; incorrect assumptions here would silently corrupt metadata rather than fail loudly.
- Study notes: when reading `sa2ul.c`, this header explains the otherwise opaque byte offsets, engine IDs, and command-label word budgets.
