# Research: sources/bpf-next/drivers/media/rc/ir-hix5hd2.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-hix5hd2.c`
- Platform raw-IR receiver driver for HiSilicon hix5hd2/hi3796cv300 SoCs, handling clock/power setup, raw-symbol extraction, and rc-core registration.
- Important pieces are `struct hix5hd2_soc_data`, `hix5hd2_ir_clk_enable()`, `hix5hd2_ir_config()`, the IRQ handler `hix5hd2_ir_rx_interrupt()`, and OF matching via `hix5hd2_ir_table`.
- Depends on platform resources, optional syscon/regmap for clock/reset bits, rc-core raw mode, OF properties (`linux,rc-map-name`), and PM hooks.
- Risk/study point: `hix5hd2_ir_config()` contains several shift/mask expressions without protective parentheses; as written, precedence can zero or misplace fields, so this function deserves close review before trusting the programmed register layout.
