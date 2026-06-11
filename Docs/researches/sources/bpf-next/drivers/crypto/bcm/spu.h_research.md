# Research: sources/bpf-next/drivers/crypto/bcm/spu.h

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/spu.h`
- Purpose: hardware-independent SPU API surface shared by SPU-M and SPU2. Defines generic cipher/hash/AEAD enums, request parameter structs, sizing constants, and function prototypes implemented by `spu.c`/`spu2.c`.
- Important symbols/configuration: `struct spu_request_opts`, `spu_cipher_parms`, `spu_hash_parms`, `spu_aead_parms`; inline helpers `spu_req_incl_icv()` and `spu_real_db_size()`; constants for padding/status/XTS/CCM formatting.
- Risks/study notes: several enum values intentionally alias each other (`HASH_MODE_NONE/HASH_MODE_HASH/HASH_MODE_XCBC`, `HASH_TYPE_*`, `CIPHER_TYPE_*`), so callers must interpret them in context rather than numerically.
