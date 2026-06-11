# Research: sources/bpf-next/fs/ocfs2/blockcheck.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/blockcheck.c`
Implements metadata integrity helpers: CRC32 validation plus single-bit ECC/Hamming encode/fix routines, with optional debugfs statistics. Key symbols are `ocfs2_hamming_encode*()`, `ocfs2_hamming_fix*()`, `ocfs2_block_check_compute*()`, `ocfs2_block_check_validate*()`, and the high-level wrappers `ocfs2_compute_meta_ecc*()` / `ocfs2_validate_meta_ecc*()`. It depends on Linux CRC/debugfs/bitops APIs and OCFS2 superblock feature gating via `ocfs2_meta_ecc()`; risks are strict assumptions about on-disk little-endian layout, the “blockcheck struct must be zeroed in-buffer during compute/validate” convention, and the stated size assumption that ECC-covered structures do not exceed 4 KiB. Study the Hamming code mapping helpers first, then the validate fast path versus ECC recovery fallback.
