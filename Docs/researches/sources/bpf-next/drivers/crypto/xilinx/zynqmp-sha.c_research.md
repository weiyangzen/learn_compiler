# Research: sources/bpf-next/drivers/crypto/xilinx/zynqmp-sha.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/xilinx/zynqmp-sha.c`
Registers a `sha3-384` shash algorithm where incremental `init/update/finup` are implemented via a fallback software shash state, while one-shot `digest` is offloaded to firmware using DMA-coherent staging buffers and a global spinlock. Key symbols are `zynqmp_sha_init_tfm()`, `__zynqmp_sha_digest()`, the static global DMA buffers `ubuf/fbuf`, and the probe/remove code that allocates DMA memory and registers the algorithm. The main visible bug/risk is in `zynqmp_sha_init_tfm()`: it compares against `crypto_shash_statesize(tfm_ctx->fbk_tfm)` before assigning `fbk_tfm`, which reads like an uninitialized-pointer mistake; more broadly, only the digest fast path is truly accelerated.
