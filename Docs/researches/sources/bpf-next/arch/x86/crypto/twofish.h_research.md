# Research: sources/bpf-next/arch/x86/crypto/twofish.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish.h`
Purpose: header for Twofish assembly entry points shared across scalar, 3-way, and AVX glue.

Important symbols/configuration: declares `twofish_enc_blk`, `twofish_dec_blk`, `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, and external `twofish_dec_blk_cbc_3way`. Includes `crypto/b128ops.h` and `crypto/twofish.h`.

Dependencies/integration: used by [twofish_avx_glue.c] and [twofish_glue_3way.c]. Encodes the split between scalar block ABI and special 3-way helpers.

Risks/study notes: `twofish_dec_blk_cbc_3way` is declared but implemented in C, not assembly, so mode-specific helpers are not uniformly low-level.
