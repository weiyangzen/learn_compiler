# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8850.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8850.c`
Purpose: WM8850 SoC pinctrl frontend for the WMT common layer.

Important symbols/configuration: `wm8850_banks[]` resembles WM8750. Pin set covers external GPIO, more wakeup/suspend lines than WM8750, video I/O, SPI0, SD0/SD1/SD2, I2C0-2, UART0-2, and PWM outputs. `wm8850_pins[]`/`wm8850_groups[]` retain the one-pin/one-group parallel layout. Probe constructs `wmt_pinctrl_data` and calls the shared probe.

Dependencies/integration: Bound by `wm,wm8850-pinctrl`; behavior lives in the unseen WMT core.

Risks/study notes: Compared with WM8750, UART3 is absent, so downstream users cannot assume feature parity across WMT SoCs. The file remains table-centric; maintenance risk is mostly misordered or misnamed entries rather than algorithmic bugs.
