# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss.h

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss.h`
- Purpose: Internal register map, bitfields, data structures, and function prototypes for the Sun4i SS driver.
- Important symbols/config: SS register offsets and control bits (`SS_CTL`, `SS_KEY*`, `SS_IV*`, FIFO/status macros); `struct sun4i_ss_ctx`, `sun4i_ss_alg_template`, `sun4i_tfm_ctx`, `sun4i_cipher_req_ctx`, `sun4i_req_ctx`.
- Dependencies: CryptoAPI headers for skcipher/ahash/rng, runtime PM, clocks, reset, scatterwalk.
- Integration role: shared contract across `core`, `cipher`, `hash`, and `prng` implementation files.
- Risks/study notes: `sun4i_cipher_req_ctx` intentionally keeps `fallback_req` at the end for variable request-size embedding; `sun4i_ss_ctx` includes fixed bounce buffers sized from FIFO depths, so SG linearization strategy is baked into the ABI of the private context.
