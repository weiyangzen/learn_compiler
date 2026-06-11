# Research: sources/bpf-next/drivers/crypto/qce/skcipher.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/skcipher.c`
- Purpose: QCE skcipher frontend for AES, DES, and 3DES modes with DMA offload and selective software fallback.
- Important symbols/configuration: module parameter `aes_sw_max_len`, algorithm definition table `skcipher_def[]`, request completion `qce_skcipher_done()`, and fallback-aware setkey/crypt routines.
- Main flow: `qce_skcipher_crypt()` validates length/mode, decides between hardware and fallback for unsupported AES-192/XTS cases, and enqueues hardware requests; async handler builds dst SG plus result dump buffer, maps DMA, and launches CE.
- Dependencies: QCE cipher/common/core layers, DMA, crypto skcipher/des helpers.
- Integration role: registers eight block-cipher modes and adapts hardware restrictions to crypto API behavior.
- Risks/study notes: identical XTS halves and some 3DES repeated-key cases return `-ENOKEY` rather than automatically falling back; `aes_sw_max_len` warns that values `<16` break AES-GCM, showing cross-algorithm coupling through shared hardware thresholds.
