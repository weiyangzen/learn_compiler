# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8650.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8650.c`
Purpose: WM8650 WMT-family pinctrl description.

Important symbols/configuration: `wm8650_banks[]` includes register sets for data, direction, and additional control offsets (`0x480..0x4dc`). Pin inventory covers external GPIO/wakeup/suspend, SD0/SD1, video I/O, I2C, SPI0, UART0-3, and keypad rows/columns. `wm8650_pins[]` and `wm8650_groups[]` again form a strict parallel mapping. Probe simply fills `wmt_pinctrl_data`.

Dependencies/integration: DT compatible `wm,wm8650-pinctrl`; runtime logic delegated to shared WMT code.

Risks/study notes: Data-only file with the same ordering sensitivity as siblings. SD1 is split across bank 3 and bank 7 definitions, so tracing SD1 mux/debug issues will require careful attention to non-contiguous pin numbering.
