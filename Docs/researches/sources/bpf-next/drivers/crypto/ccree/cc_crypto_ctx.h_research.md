# Research: sources/bpf-next/drivers/crypto/ccree/cc_crypto_ctx.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_crypto_ctx.h`
- Purpose: defines hardware-facing crypto sizes, block lengths, key lengths, and driver enums for engines, algorithms, modes, and directions.
- Important symbols: `enum drv_cipher_mode`, `enum drv_hash_mode`, `enum drv_hash_hw_mode`, and the AES/DES/SHA size macros are the canonical vocabulary used across descriptor programming.
- Dependencies: this header is effectively foundational; most other source files include it directly or via `cc_driver.h`.
- Integration role: keeps software and hardware descriptor fields aligned on the same numeric mode values.
- Risks/study notes: enum numeric values appear ABI-sensitive to the hardware programming model, so renumbering or “cleanup” refactors would be dangerous.
