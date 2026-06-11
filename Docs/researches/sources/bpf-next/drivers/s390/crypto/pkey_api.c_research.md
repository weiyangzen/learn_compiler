# Research: sources/bpf-next/drivers/s390/crypto/pkey_api.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_api.c`
- Purpose: userspace and in-kernel API layer for protected-key operations, exposing `/dev/pkey` ioctls and a helper `pkey_key2protkey`.
- Important symbols: `key2protkey` does fast-path then slow-path handler dispatch; ioctl handlers cover secure-key generation, clear-to-secure conversion, secure/clear/blob-to-protected-key conversion, APQN lookup, and key verification; `pkey_fops` and `pkey_dev` register the misc device.
- Dependencies: pkey handler registry (`pkey_base.*`), zcrypt helper APIs for CCA specifics, kernel copy helpers, and ABI structs from `<asm/pkey.h>` transitively via `pkey_base.h`.
- Integration role: stable ABI bridge between userspace callers and handler modules; also offers in-kernel conversion via exported `pkey_key2protkey`.
- Risks: many ioctls manipulate sensitive key material and must scrub buffers; several paths allocate variable-size user buffers and depend on careful length validation; some legacy ioctls assume fixed-size embedded blobs while newer ones support variable buffers/APQN lists.
- Study notes: the file is mostly ABI marshalling. Real crypto/provider logic lives behind `pkey_handler_*` callbacks.
