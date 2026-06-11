# Research: sources/bpf-next/crypto/seqiv.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/seqiv.c`
Purpose: AEAD geniv template that derives an 8-byte IV by XORing the request IV/sequence value with a salt and prepending it to the ciphertext/AD stream. Important symbols: `seqiv_aead_encrypt()` copies/scatters the derived IV into output, `seqiv_aead_decrypt()` extracts the IV from input, and `seqiv_aead_create()` only accepts child algorithms with `ivsize == sizeof(u64)`. Dependencies: geniv helpers, AEAD child instance allocation, scatterwalk copy helpers, and optional alignment fixup using `kmemdup()`. Integration role: IV-generation wrapper for sequence-number-based protocols, mainly CTR-like modes. Risks/study notes: protocol format is fixed to an 8-byte explicit IV prefix; mis-sized children are rejected at instantiation.
