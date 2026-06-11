# Research: sources/bpf-next/drivers/crypto/omap-crypto.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/omap-crypto.c`
- Purpose: common SG alignment/copy helpers used by OMAP crypto drivers when hardware/DMA alignment constraints are not met.
- Important routines: `omap_crypto_align_sg()` decides between direct use, page-backed buffer copy (`omap_crypto_copy_sgs()`), or SG list cloning (`omap_crypto_copy_sg_lists()`); `omap_crypto_cleanup()` copies data back if needed and frees allocated pages/SGs.
- Dependencies: Linux scatterlist/scatterwalk APIs, page allocators, `sg_nents_for_len`, and caller-owned device flags for tracking copied state.
- Integration role: shared utility layer for OMAP DES/AES-style drivers to normalize SGs before DMA/PIO and unwind after completion.
- Risks/study notes: `bs` is unused in `omap_crypto_copy_sg_lists()` except as interface symmetry; cleanup correctness depends on caller passing the same `flags_shift` and original length; page allocation is `GFP_ATOMIC`, so fallback pressure is possible under load.
