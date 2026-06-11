# Research: sources/bpf-next/include/dt-bindings/gpio/nvidia,tegra264-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/nvidia,tegra264-gpio.h`
Purpose: Tegra264 GPIO specifier helpers; symbols: main, AON, and `UPHY` port enums plus `TEGRA264_*_GPIO(port, offset)` macros; deps: includes generic GPIO flags header; role: DT cell-0 encoding for three Tegra264 controller classes; risk/study note: all helpers assume 8 pins per port and rely on the caller selecting the correct controller domain.
