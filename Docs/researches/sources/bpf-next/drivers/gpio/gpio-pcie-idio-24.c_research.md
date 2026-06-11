# Research: sources/bpf-next/drivers/gpio/gpio-pcie-idio-24.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pcie-idio-24.c`
PCIe ACCES IDIO-24 family driver using two regmaps: one for the PLX PEX8311 interrupt CSR and one for the board’s own I/O space, with GPIO exported through `gpio-regmap` and interrupts through `regmap-irq`. Key logic lives in `idio_24_reg_mask_xlate()` (which maps offsets to output/input/TTL registers and consults `IDIO_24_CONTROL_REG` for TTL direction), `idio_24_handle_mask_sync()`, and `idio_24_set_type_config()`, plus the static 56-line name table. Integration is clean but hardware-shaped: FET outputs, isolated inputs, and TTL/CMOS lines are all in one GPIO namespace, while IRQ type programming is effectively per COS register segment rather than truly independent per line, so edge-mode assumptions should be checked carefully.
