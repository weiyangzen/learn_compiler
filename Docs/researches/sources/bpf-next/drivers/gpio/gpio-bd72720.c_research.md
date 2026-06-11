# Research: sources/bpf-next/drivers/gpio/gpio-bd72720.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bd72720.c`
- Purpose: GPIO/GPI/GPO driver for ROHM BD72720/BD79300-family PMICs, where actual pin mode depends on OTP settings described through firmware properties.
- Important symbols/config: `gpio_is_input` bitmap records which exposed pins are treated as GPIs; `bd72720_valid_mask()` parses string properties like `rohm,pin-dvs0`, `rohm,pin-exten0`, and `rohm,pin-fault_b` to decide which pins are valid and whether they are input or output; outputs use per-pin control registers, inputs for GPIO1/2 read status bits from `BD72720_REG_INT_ETC1_SRC`.
- Dependencies/integration/risk/study notes: integration is heavily DT-driven because OTP mode cannot be read back; `EPDEN` is always included in the valid mask in this file; study should focus on property parsing and the mixed input/output semantics across different pins.
