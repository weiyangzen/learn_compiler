# Research: sources/bpf-next/drivers/crypto/atmel-i2c.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-i2c.h`
- Purpose: protocol/header definitions for the Atmel secure-element I2C stack.
- Important symbols/configuration: packet layout constants (`WORD_ADDR_SIZE`, `CRC_SIZE`, `CMD_OVERHEAD_SIZE`), secure-element sizes (`ATMEL_ECC_NIST_P256_N_SIZE`, `ATMEL_ECC_PUBKEY_SIZE`), command opcodes/counts/latencies, wake timing constants, and the packed `struct atmel_i2c_cmd`.
- Dependencies: kernel types, hwrng type, scatterlist references via function prototypes.
- Integration role: shared ABI for `atmel-i2c.c`, `atmel-ecc.c`, and `atmel-sha204a.c`; also defines per-client private state and asynchronous work item structure.
- Risks: `struct atmel_i2c_cmd` is packed and mixes transport payload with runtime metadata (`msecs`, `rxsize`), so care is required not to transmit the tail fields accidentally; hard-coded slot/address constants embed device provisioning assumptions.
- Study notes: `tfm_count` serves two roles across users: secure-element tfm load balancing in ECC and single-read throttling for SHA204A RNG.
