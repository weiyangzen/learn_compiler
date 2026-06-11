# Research: sources/bpf-next/arch/x86/crypto/serpent_avx_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent_avx_glue.c`
Purpose: registers AVX 8-way Serpent ECB/CBC implementations and exports the 8-way assembly symbols for reuse.

Important symbols/configuration: priority 500; `EXPORT_SYMBOL_GPL` on `serpent_ecb_enc_8way_avx`, `serpent_ecb_dec_8way_avx`, and `serpent_cbc_dec_8way_avx`. ECB and CBC decrypt use `ecb_cbc_helpers.h` macros with 8-block vector chunks then scalar fallback.

Dependencies/integration: sits between AVX2 and SSE2 layers: AVX2 glue includes its header and falls back to these symbols. Uses `__serpent_setkey` into `struct serpent_ctx`.

Risks/study notes: symbol export is the main integration distinction versus CAST/CBC glue files. Feature check only validates SSE/YMM xstate, so actual AVX instruction availability is assumed by platform config/build.
