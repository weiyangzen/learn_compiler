# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.c`
- Purpose: software implementation of AV1 film grain block generation for luma and chroma.
- Important symbols: `gaussian_sequence[2048]`, `clamp()`, `round_power_of_two()`, `rockchip_av1_init_random_generator()`, `rockchip_av1_update_random_register()`, `rockchip_av1_get_random_number()`, `rockchip_av1_generate_luma_grain_block()`, `rockchip_av1_generate_chroma_grain_block()`.
- Configuration/state: uses a 16-bit LFSR-like random generator seeded from `random_seed` and channel-specific constants, then shapes Gaussian noise with AR coefficients, coefficient lag, bit depth, and grain scaling. Luma output is `73x82`; chroma outputs are `38x44` and optionally incorporate averaged luma grain.
- Dependencies: local header only.
- Integration role: deterministic grain synthesis helper that can populate frame-level film-grain state for AV1 decode/output handling.
- Risks: indexing and window bounds are hand-coded; AR neighbor traversal stops with `break` on `(0,0)` inside the inner loop, which is intentional but worth checking carefully; behavior changes materially with `num_*_points` and `chroma_scaling_from_luma`.
- Study notes: the algorithm is clearer if split mentally into three phases: seed/random fill, AR refinement, optional luma-to-chroma coupling.
