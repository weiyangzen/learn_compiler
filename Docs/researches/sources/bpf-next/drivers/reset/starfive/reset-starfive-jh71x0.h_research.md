# Research: sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.h

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.h`
- Purpose: public prototype for the StarFive shared registration helper.
- Key symbols: `reset_starfive_jh71x0_register(...)` takes device, OF node, assert/status bases, optional asserted bitmap, reset count, and owner module.
- Dependencies/integration: consumed by both JH7100 and JH7110 frontends.
- Risks/study notes: header intentionally exposes only the registration API, not internal structs.
