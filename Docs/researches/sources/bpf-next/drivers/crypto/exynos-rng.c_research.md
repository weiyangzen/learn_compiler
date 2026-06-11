# Research: sources/bpf-next/drivers/crypto/exynos-rng.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/exynos-rng.c`
Platform RNG driver exposing Exynos PRNG hardware through the crypto RNG API as `"stdrng"`/`"exynos_rng"`. Core logic is `exynos_rng_set_seed()`, `exynos_rng_get_random()`, periodic self-reseeding in `exynos_rng_reseed()`, and suspend/resume seed preservation; probe wires clocks, MMIO, DT match data, and `crypto_register_rng()`. Dependencies are platform/OF/clock frameworks plus `crypto/internal/rng.h`; integration role is a single-device global `exynos_rng_dev` used by `exynos_rng_kcapi_init()`. Risks are visible in the singleton design and polling behavior: only one device can bind, generation is busy-wait based with bounded retries, and reseeding/resume correctness relies on the seed-done/status bits behaving exactly as expected.
