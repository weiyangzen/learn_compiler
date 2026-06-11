# Research: sources/bpf-next/include/dt-bindings/gpio/tegra-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/tegra-gpio.h`
Purpose: legacy generic Tegra GPIO port encoding; symbols: `TEGRA_GPIO_PORT_A..FF` and `TEGRA_GPIO(port, offset)`; deps: includes generic GPIO flags; role: DT cell-0 construction for earlier Tegra bindings; risk/study note: macro is purely arithmetic and cannot catch invalid port/offset combinations.
