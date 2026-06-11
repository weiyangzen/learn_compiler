# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.c`
Implements `qat_alg_dec_lz4s`, a decoder that turns QAT LZ4S-style output into `ZSTD_Sequence` plus literals, inserting explicit block delimiters to keep decompressed block sizes within `ZSTD_BLOCKSIZE_MAX`. It is used by the compression completion path to synthesize ZSTD output from LZ4S hardware results.

Important symbols are `emit_delimiter`, `QAT_ZSTD_BLOCK_MAX`, `QAT_ZSTD_LIT_COPY_LEN`, and the token parsing logic. Risks/study notes: the parser assumes valid LZ4S framing from hardware, sequence-capacity overflow is explicitly guarded, and literal copying uses fixed 8-byte chunks past logical ends, relying on scratch buffer slack rather than byte-precise bounds.
