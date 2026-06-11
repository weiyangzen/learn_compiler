# Research: sources/bpf-next/arch/x86/crypto/blowfish_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/blowfish_glue.c`
Purpose: Crypto API glue for the Blowfish assembly backend.

Important symbols/configuration: Registers both a legacy cipher algorithm (`blowfish-asm`) and skcipher ECB/CBC algorithms. ECB prefers `blowfish_enc_blk_4way` / `blowfish_dec_ecb_4way`, CBC decrypt prefers `blowfish_dec_cbc_4way`, while CBC encrypt remains scalar. `force` module parameter overrides CPU blacklisting.

Dependencies: Blowfish generic key schedule/types, `ecb_cbc_helpers.h`, the assembly entry points, and x86 CPU vendor/model information.

Integration role: Publishes accelerated Blowfish implementations and prevents use on Pentium 4 by default because the 64-bit rotate-heavy assembly is known to underperform there.

Risks: CBC encrypt has no parallel path in this file, so performance is asymmetric. The blacklist is heuristic and vendor/model specific; forcing load may hurt performance but not correctness.

Study notes: This is a conventional glue layer; the most distinctive logic is `is_blacklisted_cpu()` and the split between cipher API and skcipher API registration.
