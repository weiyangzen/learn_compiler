# Research: sources/bpf-next/arch/x86/crypto/serpent-sse2.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-sse2.h`
Purpose: architecture-selecting header for Serpent SSE2 helpers.

Important symbols/configuration: on 32-bit, `SERPENT_PARALLEL_BLOCKS=4` and wrappers map to `__serpent_enc_blk_4way`/`serpent_dec_blk_4way`; on 64-bit, `SERPENT_PARALLEL_BLOCKS=8` and wrappers map to `__serpent_enc_blk_8way`/`serpent_dec_blk_8way`. Inline helpers expose uniform `serpent_enc_blk_xway`, `serpent_enc_blk_xway_xor`, and `serpent_dec_blk_xway`.

Dependencies/integration: used by [serpent_sse2_glue.c]. Depends on `struct serpent_ctx` and `bool`.

Risks/study notes: this header hides ABI differences between 32-bit and 64-bit assembly, so it is the key place to understand mode glue portability.
