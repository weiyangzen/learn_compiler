# Research: sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.c`
- Purpose: shared StarFive JH71x0 reset-controller implementation handling assert/deassert/reset/status with register polling.
- Key symbols: `jh71x0_reset_update()` performs RMW under spinlock, writes assert register bit, then polls corresponding status bit with `readl_poll_timeout_atomic()` until expected state; optional `asserted[]` inverts status meaning per bit.
- Dependencies/integration: reusable helper `reset_starfive_jh71x0_register()` is exported for both platform and auxiliary frontends.
- Risks/study notes: comment notes deassert can hang if associated clock is gated; 1 ms poll timeout is fixed; status behavior depends heavily on whether `asserted` is NULL.
