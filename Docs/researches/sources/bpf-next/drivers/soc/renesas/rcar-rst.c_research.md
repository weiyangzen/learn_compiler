# Research: sources/bpf-next/drivers/soc/renesas/rcar-rst.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/rcar-rst.c`
Purpose: Early reset/WDT helper for R-Car/RZ/G families, plus optional realtime-core boot-address programming.

Important symbols/configuration: `struct rst_config` captures MODEMR offset and SoC-specific hooks. `rcar_rst_init()` finds the DT match, maps registers, caches `saved_mode`, optionally enables watchdog reset, and installs `rcar_rst_set_rproc_boot_addr_func`. `rcar_rst_set_gen3_rproc_boot_addr()` programs `CR7BAR` after validating 256 KiB alignment. Public APIs are `rcar_rst_read_mode_pins()` and exported `rcar_rst_set_rproc_boot_addr()`.

Dependencies/integration: Early init, DT compatible matching, low-level MMIO, consumers of `linux/soc/renesas/rcar-rst.h`.

Risks/study notes: Global state (`rcar_rst_base`, callback pointer) assumes one matching reset block. The Gen3 rproc boot-address path rejects misaligned addresses and writes the address twice, second time with enable bit set.
