# Research: sources/bpf-next/arch/x86/crypto/serpent-avx.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-avx.h`
Purpose: small public header for Serpent AVX helpers.

Important symbols/configuration: defines `SERPENT_PARALLEL_BLOCKS 8` and declares `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`.

Dependencies/integration: included by AVX and AVX2 glue so AVX2 code can fall back to the 8-way AVX path for smaller batches.

Risks/study notes: this header fixes the 8-way ABI contract; any signature drift must stay synchronized with assembly and glue modules.
