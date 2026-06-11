# Research: sources/bpf-next/drivers/soc/renesas/rz-sysc.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/rz-sysc.c`
Purpose: Generic RZ system-controller platform driver that registers the SoC with `soc_device` and publishes a constrained syscon regmap.

Important symbols/configuration: `rz_sysc_soc_init()` derives `soc_id` text from the matched compatible, reads the device-ID register, extracts revision/specific ID with masks from `struct rz_sysc_soc_id_init_data`, validates expected ID, optionally calls SoC-specific `print_id`, and registers the SoC. `rz_sysc_probe()` maps MMIO, builds a `regmap_config` from the matched `struct rz_sysc_init_data`, creates a regmap, and registers it with `of_syscon_register_regmap()`.

Dependencies/integration: Consumes per-SoC `*_init_data` from the sibling files and struct definitions from `rz-sysc.h`. Registered as `subsys_initcall`, so other SYSC clients can later obtain the syscon regmap.

Risks/study notes: `soc_id` extraction assumes compatibles contain `"vendor,soc-suffix"` and a `-` delimiter. The regmap is intentionally sparse via function pointers; clients cannot access unspecified registers through syscon.
