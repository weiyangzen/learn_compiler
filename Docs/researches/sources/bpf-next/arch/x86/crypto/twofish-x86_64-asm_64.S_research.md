# Research: sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64.S`
Purpose: x86_64 scalar Twofish encrypt/decrypt block implementation.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`; uses direct register rotations, table lookups, and whitening macros with the same `s0..s3/w/k` offsets as other Twofish files. The last round prepares output whitening/state layout slightly differently.

Dependencies/integration: base implementation used by [twofish_glue.c], by 3-way/AVX glue for scalar leftovers, and declared in [twofish.h]. Includes `<linux/cfi_types.h>` and `<asm/asm-offsets.h>` for symbol/ABI support.

Risks/study notes: `%rdi` context is copied to `%r11` to free legacy byte-addressable registers for lookup indexing, which is a recurring x86_64 assembly pattern here. This file is the simplest reference point for understanding the algorithm before reading vectorized variants.
