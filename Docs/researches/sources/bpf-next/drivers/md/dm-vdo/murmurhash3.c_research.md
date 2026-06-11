# Research: sources/bpf-next/drivers/md/dm-vdo/murmurhash3.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/murmurhash3.c`
- Purpose: local MurmurHash3 x64 128-bit implementation for hashing arbitrary byte buffers.
- Important symbols/config:
  - `rotl64`, `fmix64`, `murmurhash3_128`.
  - Uses little-endian unaligned load/store helpers.
- Dependencies/integration:
  - Self-contained except for kernel unaligned helpers and the matching header.
- Risks:
  - Output buffer is treated as `u64[2]`; caller must provide at least 16 writable bytes.
  - Algorithm is non-cryptographic; unsuitable for adversarial inputs.
- Study notes:
  - Tail handling uses `fallthrough` switch style and finalizes into two 64-bit words.
