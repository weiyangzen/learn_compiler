# Research: sources/bpf-next/include/linux/mfd/rohm-bd72720.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd72720.h`
Large definition header for BD72720, covering regulator IDs, a very dense IRQ namespace, and two logical register spaces split by I2C address (`0x4b` common PMIC, `0x4c` charger/measurement). Important integration points are the reordered IRQ enum for regmap-irq/device-tree friendliness, `BD72720_I2C4C_ADDR_OFFSET` for virtualizing the second address into one register namespace, and GPIO/RTC/charger/meter register blocks. Main risk is maintenance complexity: duplicated bit positions across many interrupt status bytes and mixed inline `#define`s inside enums make off-by-one and source-register mismatches easy.
