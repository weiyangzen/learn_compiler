# Research: sources/bpf-next/drivers/gpio/gpio-kempld.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-kempld.c`
- Purpose: Kontron PLD GPIO driver with optional nested IRQ support and batched bit operations over PLD mutex-protected register accesses.
- Important symbols/configuration: `out_lvl_reg` switches between shared level register and dedicated output-level register depending on PLD spec version; `kempld_gpio_pincount()` infers pin count by probing event register behavior; IRQ state is staged in `ien`, `evt_low_high`, `evt_lvl_edge` and committed in `irq_bus_sync_unlock`.
- Dependencies/integration: platform child under KEMPLD MFD; uses `kempld_read/write{8,16}` and MFD mutex helpers; optional legacy IRQ can be overridden by module parameter `gpio_irq`.
- Risks/study notes: pin count detection is clever but hardware-dependent; IRQ setup only proceeds if BIOS-programmed IRQ register is valid; `handle_nested_irq()` is used from a threaded parent handler, so child IRQ latency includes I/O locking.
