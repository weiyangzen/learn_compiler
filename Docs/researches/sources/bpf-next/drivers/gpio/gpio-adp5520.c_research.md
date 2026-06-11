# Research: sources/bpf-next/drivers/gpio/gpio-adp5520.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-adp5520.c`
- Purpose: platform GPIO child for the ADP5520 PMIC MFD, exposing only GPIO-capable pins selected by platform data.
- Important symbols/config: `struct adp5520_gpio` keeps a LUT from logical GPIO index to hardware bit and a bitmap of lines currently treated as outputs; probe requires `struct adp5520_gpio_platform_data`, filters enabled pins via `gpio_en_mask`, and programs PMIC registers such as `ADP5520_GPIO_CFG_*`, `GPIO_OUT`, `GPIO_PULLUP`, and `LED_CONTROL`.
- Dependencies/integration/risk/study notes: tightly coupled to the ADP5520 MFD API (`adp5520_read/set_bits/clr_bits`) and legacy platform data rather than firmware properties; there is no IRQ support here; because output tracking is software-maintained, correctness depends on all direction changes flowing through this driver.
