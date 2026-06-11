# Research: sources/bpf-next/arch/powerpc/platforms/powernv/rng.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/rng.c`
Purpose: PowerNV RNG bring-up chooses between POWER9+ `DARN` and the older `ibm,power-rng` MMIO device, then wires the winner into `ppc_md.get_random_seed`. Key symbols are `struct pnv_rng`, per-CPU `pnv_rng`, `rng_whiten()`’s rolling parity mask, `pnv_get_random_darn()`, and the early/late init split (`pnv_get_random_long_early()`, `pnv_rng_late_init()`).

Dependencies/integration: depends on CPU feature probes, OF device-tree discovery, big-endian MMIO reads, and PowerPC real-mode access (`__raw_rm_readq`). Main risks are weak-looking software whitening assumptions, no visible locking around shared `struct pnv_rng` state beyond per-CPU pointer selection, and fallback behavior that silently returns no seed if slab/DT setup is unavailable.
