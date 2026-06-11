# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-db8500.c

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-nomadik-db8500.c`
- DB8500 SoC data file for the Nomadik pinctrl core. It is almost entirely declarative: pin numbers, human-readable pin names, mux groups, function-to-group mappings, and PRCM-backed Alternate-Cx metadata.
- Important symbols are `nmk_db8500_pins[]`, `nmk_db8500_groups[]`, `nmk_db8500_functions[]`, `db8500_altcx_pins[]`, `db8500_prcm_gpiocr_regs[]`, and `nmk_db8500_soc`. `nmk_pinctrl_db8500_init()` just returns that static descriptor block to the common driver.
- Pin numbering is sparse and intentionally includes “Hole” gaps. That matters because later code treats pins as global GPIO offsets, while the pin descriptor list only exposes routed/usable pins.
- Group naming encodes peripheral, alt column, and slice number, e.g. `u0_a_1`, `i2c2_b_2`. The file models a large mux surface: UART/MSP/I2C/MMC/LCD/keypad/modem/HSI/USB plus multiple “Other Cx” modes that need extra PRCM GPIOCR bits beyond plain ALT C.
- Dependencies are the Nomadik GPIO/pinctrl types and macros from `<linux/gpio/gpio-nomadik.h>` and the generic pinctrl descriptors from `<linux/pinctrl/pinctrl.h>`. The PRCM Alternate-Cx table is consumed by common logic in `pinctrl-nomadik.c`.
- Visible risks: this table is hand-maintained and already shows name drift. `msp0` function groups reference `"msp0rfstck_a_1"` while the declared group is `msp0rfsrck_a_1`, and `uartmod` references `"uartmod_tx_c_1"` while the declared group name pattern is `uartmodtx_c_1`. Those string mismatches can make valid groups unreachable from DT/function selection. The PRCM comments also include unresolved uncertainty (`"STMAPE or U2_RXD ???"`), which is a study target.
