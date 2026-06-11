# Research: sources/bpf-next/drivers/media/i2c/aptina-pll.c

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/aptina-pll.c`
- Purpose: generic Aptina sensor PLL solver that computes `n`, `m`, and `p1` divisors/multipliers for a requested pixel clock under sensor-specific limits.
- Important symbols: `aptina_pll_calculate()` reduces the target ratio using `gcd()`, derives admissible multiplier-factor bounds (`mf_min`/`mf_max`), then searches even `p1` values and compatible multiplier factors satisfying internal/output clock constraints.
- Dependencies/integration: small helper library for sensor drivers; depends only on `struct device` for logging, math helpers (`gcd`, `DIV_ROUND_UP`, `roundup`), and the public types in `aptina-pll.h`.
- Risks/study notes: the solver mutates `pll->m` from a reduced ratio into the final multiplier, so callers must treat `struct aptina_pll` as in/out state; search favors the highest acceptable `p1` with the lowest admissible `mf`, which is part of the ABI behavior for consumers.
