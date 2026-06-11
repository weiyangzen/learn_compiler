# Research: sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7110.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7110.c`
- Purpose: JH7110 auxiliary reset driver that instantiates multiple reset domains from a parent clock/reset provider base mapping.
- Key symbols: `jh7110_reset_info` supplies `nr_resets` and per-domain assert/status offsets for `sys`, `aon`, `stg`, `isp`, and `vout`; probe unwraps `jh71x0_reset_adev` and reuses `reset_starfive_jh71x0_register()`.
- Dependencies/integration: auxiliary device names are emitted by the JH7110 system clock driver; shared helper gets parent OF node rather than auxiliary node.
- Risks/study notes: no per-domain asserted-bitmap is provided (`NULL`), so shared core uses default non-inverted status handling.
