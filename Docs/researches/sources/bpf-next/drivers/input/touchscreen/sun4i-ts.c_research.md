# Research: sources/bpf-next/drivers/input/touchscreen/sun4i-ts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/sun4i-ts.c`
- Purpose: Allwinner sun4i/sun5i/sun6i resistive touchscreen and SoC temperature driver sharing one controller block.
- Key symbols/config: register programming in `sun4i_ts_probe()` sets ADC timing, sensitivity, filtering, temperature period, and TP mode; `sun4i_ts_irq_handle_input()` ignores the first post-release sample to avoid stale coordinates.
- Dependencies/integration: MMIO platform driver, hwmon + thermal registration, optional touchscreen input gated by DT property `allwinner,ts-attached`, OF compatibles for multiple SoCs.
- Risks/study notes: driver intentionally exposes only single-touch despite hardware dual-touch hints; temperature conversion constants vary by compatible and are partly heuristic; input IRQ masking is changed in open/close while temperature IRQ stays active.
