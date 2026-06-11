# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-cipher.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-cipher.c`
- Purpose: Implements Sun8i CE skcipher offload for AES and 3DES using DMA-mapped task descriptors and `crypto_engine`, with comprehensive fallback checks.
- Important symbols/config: `sun8i_ce_cipher_need_fallback()` rejects requests with too many SGs, bad IV/length constraints, non-16-byte sizes, or non-word-aligned SG geometry; `sun8i_ce_cipher_prepare()/unprepare()` map keys, IVs, and SGs into a `ce_task`; `sun8i_ce_skencrypt()/skdecrypt()` queue work to a selected engine flow.
- Dependencies: unseen `sun8i-ce.h` types (`ce_task`, `sun8i_ce_dev`, variant tables, `sun8i_ce_run_task()`), DMA API, crypto engine framework, skcipher fallback transforms, runtime PM.
- Integration role: this is the async offload path for the Sun8i CE cipher algorithms; unlike Sun4i SS, it uses descriptor-based DMA and per-flow engines.
- Risks/study notes: fallback policy is strict and driven by hardware descriptor limits/alignment; decrypt preserves the last ciphertext block for IV restoration; keys are allocated with `GFP_DMA` and freed with `kfree_sensitive()` on exit, which is stronger key hygiene than the Sun4i SS path.
