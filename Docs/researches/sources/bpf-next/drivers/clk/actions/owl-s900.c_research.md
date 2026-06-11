# Research: sources/bpf-next/drivers/clk/actions/owl-s900.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-s900.c`
Largest visible OWL SoC description, covering S900 clocks and resets. It adds assist/eDP PLLs, more I2C instances, split NAND clocks, multiple GPU subclocks, sensor/thermal/speed sensor clocks, and a large reset map spanning both reset registers. Integration role is again static hardware topology plus platform driver registration for `"actions,s900-cmu"`. Risks/study notes: the same probe error-handling gap exists; comments show policy decisions such as keeping `pwm2` ungated due to bootloader/backlight state uncertainty.
