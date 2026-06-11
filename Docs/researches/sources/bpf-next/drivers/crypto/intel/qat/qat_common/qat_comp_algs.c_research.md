# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_algs.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_algs.c`
Implements asynchronous compression algorithm registration and request handling for deflate and ZSTD-related modes. It builds compression/decompression requests, submits them through QAT rings, handles completions, provides ZSTD/LZ4S hybrid processing, and manages fallback to software `zstd` when hardware limits are exceeded.

Important areas are `qat_comp_generic_callback`, `qat_comp_alg_compress_decompress`, the per-stream ZSTD scratch allocator, and the dual registration model (`qat_acomp_zstd_lz4s` vs `qat_acomp_zstd_native`). Risks/study notes: produced-size/overflow handling is subtle, the LZ4S-to-ZSTD path depends on temporary buffers and sequence decoding, and algorithm exposure depends on capability bits `ADF_ACCEL_CAPABILITIES_EXT_ZSTD_LZ4S` and `ADF_ACCEL_CAPABILITIES_EXT_ZSTD`.
