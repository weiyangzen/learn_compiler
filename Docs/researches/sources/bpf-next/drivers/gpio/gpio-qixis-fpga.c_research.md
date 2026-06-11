# Research: sources/bpf-next/drivers/gpio/gpio-qixis-fpga.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-qixis-fpga.c`
Very small gpio-regmap wrapper for NXP Layerscape QIXIS FPGA/CPLD one-byte GPIO blocks, with line direction fixed by per-compatible configuration. Probe either reuses a parent regmap with a DT `reg` offset or creates a local 8-bit MMIO regmap, then registers 8 GPIOs and marks `fixed_direction_output` from the chosen `qixis_cpld_gpio_config`. Integration is straightforward platform/OF gpio-regmap; the main visible risk is that `device_get_match_data()` is not null-checked before dereferencing `cfg->output_lines`.
