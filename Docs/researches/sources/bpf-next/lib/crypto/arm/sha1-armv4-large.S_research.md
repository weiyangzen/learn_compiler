# Research: sources/bpf-next/lib/crypto/arm/sha1-armv4-large.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha1-armv4-large.S`
Highly optimized ARMv4 SHA-1 block transform imported from CRYPTOGAMS/OpenSSL and exported as `sha1_block_data_order`. It unrolls the 80 rounds in grouped phases, manually expands the message schedule on the stack, uses different constants for rounds 0-19 / 20-39 / 40-59 / 60-79, and carries endian-fixup logic for ARM little-endian loads. Dependencies are the SHA-1 state layout in memory and Linux symbol macros. Risks are mostly maintenance-related: this is dense hand-scheduled assembly with architecture-tuned pipeline assumptions, so functional changes are difficult and verification should rely on test vectors rather than local reasoning alone.
