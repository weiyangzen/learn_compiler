# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-cipher.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-cipher.c`
- Purpose: Implements synchronous Sun4i SS block-cipher operations for AES/DES/3DES ECB/CBC, including direct FIFO-driven SG handling and software fallback.
- Important symbols/config: `sun4i_ss_opti_poll()` handles aligned word-multiple SGs; `sun4i_ss_cipher_poll()` handles mixed SG layouts via bounce buffers; `sun4i_ss_cipher_poll_fallback()` routes unsupported requests to a fallback skcipher; algorithm entry points just set `rctx->mode`.
- Dependencies: CryptoAPI skcipher interfaces, SS register definitions from `sun4i-ss.h`, SG iterators, runtime PM, fallback transforms allocated in `sun4i_ss_cipher_init()`.
- Integration role: this is the execution backend used by the algorithm templates registered in `sun4i-ss-core.c`.
- Risks/study notes: hardware access is serialized by `ss->slock`; direct hardware path requires block-aligned lengths and often 4-byte SG alignment; IV handling saves/restores the trailing ciphertext block for CBC decrypt; keys remain copied in `op->key` and are not explicitly scrubbed on exit in visible code.
