# Research: sources/bpf-next/arch/x86/crypto/serpent-sse2-x86_64-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent-sse2-x86_64-asm_64.S`
Purpose: x86_64 SSE2 Serpent implementation processing 8 blocks in parallel.

Important symbols/configuration: exports `__serpent_enc_blk_8way` and `serpent_dec_blk_8way`. It uses paired XMM register banks (`*1`/`*2`) to cover eight blocks and includes optional XOR-store mode on encrypt via `%rcx`.

Dependencies/integration: paired with [serpent-sse2.h] and [serpent_sse2_glue.c] for 64-bit SSE2 acceleration. Uses direct key broadcasts from `serpent_ctx` and local transpose helpers instead of shared AVX glue.

Risks/study notes: decrypt wrapper logic is absent here; CBC-specific chaining for x86_64 SSE2 is done in C. The code path is performance-oriented but avoids AVX state requirements, making it the lower-priority fallback for Serpent vector acceleration.
