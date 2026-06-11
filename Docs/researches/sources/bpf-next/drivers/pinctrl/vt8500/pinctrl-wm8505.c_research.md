# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8505.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8505.c`
Purpose: WM8505 SoC pinctrl frontend using the WMT shared core.

Important symbols/configuration: `wm8505_banks[]` describes eleven banks, including bank 10 at offsets `0x500..0x50c`, unlike VT8500. Pin IDs cover external GPIO/wakeup, SD/MMC, video in/out, NOR address/data buses, AC97, serial flash, SPI, UART, and I2C. `wm8505_pins[]` provides descriptors; `wm8505_groups[]` is the same-order name list. Probe allocates `wmt_pinctrl_data` and forwards to `wmt_pinctrl_probe()`.

Dependencies/integration: Bound via `wm,wm8505-pinctrl`; relies entirely on the shared WMT implementation for behavior.

Risks/study notes: As with VT8500, bank ordering and group-name ordering are structural contracts. The NOR/VDOUT-sized pin ranges are large, so off-by-one mistakes would be costly but are not apparent in this excerpt.
