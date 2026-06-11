# Research: sources/bpf-next/crypto/crc32c.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/crc32c.c`
- Similar wrapper for Castagnoli CRC-32C, registered as `crc32c`. It stores an initial key/seed in `struct chksum_ctx`, updates with `crc32c()`, and returns `~crc` on finalization/digest, with `crc32c_cra_init()` defaulting the seed to `~0`.
- Integration is checksum-as-shash for kernel consumers expecting CRC32C semantics. Risks/study notes: behavior differs from `crc32.c` in both default seed and final XOR policy, so the two wrappers are not interchangeable despite near-identical structure.
