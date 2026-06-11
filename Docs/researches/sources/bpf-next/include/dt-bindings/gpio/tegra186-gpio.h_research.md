# Research: sources/bpf-next/include/dt-bindings/gpio/tegra186-gpio.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/gpio/tegra186-gpio.h`
Purpose: Tegra186 split main/AON GPIO encoding; symbols: `TEGRA186_MAIN_GPIO_PORT_*`, `TEGRA186_AON_GPIO_PORT_*`, and corresponding arithmetic macros; deps: includes generic GPIO flags; role: DT specifier construction per controller block; risk/study note: same numeric offsets can exist in both domains, so phandle context is required.
