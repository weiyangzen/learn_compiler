# Research: sources/bpf-next/drivers/reset/sti/reset-syscfg.h

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/sti/reset-syscfg.h`
- Purpose: declarative interface for syscfg-based reset controllers.
- Key symbols: `syscfg_reset_channel_data`, helper macros `_SYSCFG_RST_CH` / `_NO_ACK`, and `syscfg_reset_controller_data` with `wait_for_ack` and `active_low`.
- Dependencies/integration: included by SoC description files like `reset-stih407.c`.
- Risks/study notes: channel descriptions key off syscon compatible strings, so bindings must guarantee those syscon nodes exist and are unique.
