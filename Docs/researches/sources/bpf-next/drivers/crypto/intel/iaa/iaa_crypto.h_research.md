# Research: sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto.h

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto.h`
Purpose: shared internal header for the Intel IAA crypto subdriver.

Important symbols/configuration:
- Operation flags and hardware status/error constants such as `IAA_COMP_FLAGS`, `IAA_DECOMP_FLAGS`, completion timeout, and analytics/buffer-overflow codes.
- Core objects:
  - `struct iaa_wq`: wraps an `idxd_wq` with reference counting, removal state, device backlink, and stats.
  - `struct iaa_device`: per-IAA device with workqueue list, per-mode compression tables, and stats.
  - `struct iaa_device_compression_mode` and `struct iaa_compression_mode`: global mode definitions vs per-device DMA-instantiated mode state.
  - `struct aecs_comp_table_record`: packed hardware AECS layout containing CRC/checksum state, bit accumulator, and Huffman tables.
  - `struct iaa_compression_ctx`: per-TFM runtime mode (`fixed`), verify flag, async mode, and IRQ policy.
- Exports mode-management functions and global device-list state.

Dependencies:
- Linux crypto core, `idxd`, and UAPI IAA structures.

Integration role:
- Central contract between `iaa_crypto_main.c`, fixed-mode table setup, and optional stats code.
- Encodes the driver’s hardware-facing AECS table layout.

Risks:
- `struct aecs_comp_table_record` is hardware ABI; packing/alignment mistakes would break compression.
- Refcount/removal fields in `iaa_wq` are concurrency-sensitive.

Study notes:
- Read this before the `.c` files; it defines the layering between global compression modes, per-device mode instantiations, and per-request runtime context.
