# Research: sources/bpf-next/include/dt-bindings/pinctrl/lochnagar.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/lochnagar.h`
Purpose: pin number namespaces for Cirrus Lochnagar1 and Lochnagar2 boards. Important symbols: `LOCHNAGAR1_PIN_*` and a much larger `LOCHNAGAR2_PIN_*` table covering reset GPIOs, codec/DSP GPIOs, audio serial pins, UARTs, DMIC/PDM lines, I2C, and clocks. Dependencies/integration: used by board-level pinctrl/GPIO bindings for these FPGA/audio platforms. Risks/study notes: Lochnagar1 and Lochnagar2 have separate numbering spaces; consumers must pick the right namespace for the board revision.
