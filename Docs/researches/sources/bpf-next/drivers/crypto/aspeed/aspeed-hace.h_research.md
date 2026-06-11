# Research: sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.h`
- Purpose: shared register/bitfield definitions and core data structures for the Aspeed HACE crypto and hash drivers.
- Important symbols/configuration: MMIO offsets for crypto and hash engines; command bit macros for AES/DES modes, SG controls, interrupt enables, and hash algorithm selection; fixed DMA buffer sizes (`0xa000` for crypto/hash source and destination SG storage); `AST2500_VERSION`/`AST2600_VERSION` enum.
- Dependencies: Linux crypto types (`skcipher`, `ahash`, `crypto_engine`), DMA/IRQ/kernel primitive headers.
- Integration role: provides the ABI between `aspeed-hace.c`, `aspeed-hace-crypto.c`, and `aspeed-hace-hash.c`, especially shared device state (`aspeed_hace_dev`) and per-engine runtime state (`aspeed_engine_hash`, `aspeed_engine_crypto`).
- Risks: structure layout is part of the internal contract across multiple translation units; buffer-size constants directly bound descriptor count and maximum bounce-buffer payload, so changing them has cross-file implications.
- Study notes: `HACE_CMD_IV_REQUIRE` is the key convenience macro for deciding when IV save/restore is necessary; `aspeed_sg_list` is the hardware SG descriptor format used by AST2600 fast paths.
