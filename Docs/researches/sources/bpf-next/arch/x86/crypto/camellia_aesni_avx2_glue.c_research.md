# Research: sources/bpf-next/arch/x86/crypto/camellia_aesni_avx2_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia_aesni_avx2_glue.c`
Purpose: Crypto API glue for AVX2/AES-NI Camellia.

Important symbols/configuration: Defines two width constants locally: 16-way and 32-way. ECB falls back in order 32-way, 16-way, 2-way, scalar. CBC decrypt does the same; CBC encrypt remains scalar. Init checks AVX, AVX2, AES, and OSXSAVE before registering `ecb-camellia-aesni-avx2` / `cbc-camellia-aesni-avx2` at priority 500.

Dependencies: `camellia.h`, `ecb_cbc_helpers.h`, assembly entry points for 32-way operations declared in this file.

Integration role: High-priority Camellia skcipher provider on AVX2-capable machines.

Risks: Only decrypt has wide CBC paths; encrypt never uses vector backends here. The width constants are local rather than sourced from a shared header, so drift is possible if assembly widths change.

Study notes: This file is the Camellia analogue of `aria_aesni_avx2_glue.c`, but without CTR mode or runtime dispatch tables.
