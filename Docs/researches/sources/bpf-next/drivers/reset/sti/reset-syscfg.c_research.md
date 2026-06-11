# Research: sources/bpf-next/drivers/reset/sti/reset-syscfg.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/sti/reset-syscfg.c`
- Purpose: generic reset controller for scattered syscfg regmap fields, optionally with ack polling.
- Key symbols: per-channel `regmap_field *reset` and optional `*ack`; `syscfg_reset_program_hw()` writes reset bit with optional active-low inversion and polls ack field when configured; `syscfg_reset_controller_register()` resolves each channel’s syscon by compatible string.
- Dependencies/integration: sits beneath STiH407 and any similar syscfg-based reset providers; uses plain `reset_controller_register()` rather than devm.
- Risks/study notes: control channels may live in different syscon regmaps within one controller; lack of remove path means lifetime is assumed system-long.
