# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-merrifield.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-merrifield.c`
Purpose: Merrifield SoC pinctrl descriptor built on the separate Tangier-family core rather than the PCH-style Intel core.

Important symbols/configuration: `mrfld_pins[]` enumerate Tangier families; mux groups/functions expose `sdio`, `i2s2`, `spi5`, `uart0/1/2`, and `pwm0-3`; `mrfld_families[]` use `TNG_FAMILY` / `TNG_FAMILY_PROTECTED` to mark register families and protected ranges; `mrfld_soc_data` is `struct tng_pinctrl`. Integration role: ACPI HID `INTC1002`, probed by `devm_tng_pinctrl_probe`; imports namespace `PINCTRL_TANGIER`, not `PINCTRL_INTEL`. Dependencies: `pinctrl-tangier.h` and the Tangier core ABI. Risks/study notes: family layout is the key abstraction here, not Intel communities/GPPs. Protected families indicate access restrictions that downstream code must respect.
