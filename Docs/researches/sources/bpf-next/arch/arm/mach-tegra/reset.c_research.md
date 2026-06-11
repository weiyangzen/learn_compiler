# Research: sources/bpf-next/arch/arm/mach-tegra/reset.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/reset.c`
- Purpose: initializes the Tegra CPU reset handler by copying IRAM code and programming the hardware reset vector or firmware boot address.
- Important symbols: `tegra_cpu_reset_handler_set()`, `tegra_cpu_reset_handler_enable()`, `tegra_cpu_reset_handler_init()`, and `is_enabled`.
- Dependencies/integration: writes `__tegra_cpu_reset_handler_data` entries, uses trusted-foundations presence, optional PM resume vector, and fallback direct reset-vector programming if firmware lacks `set_cpu_boot_addr`.
- Risks/study notes: hard `BUG()`s on irrecoverable setup failures; must be the sole writer of the EVP reset vector; copies code into a fixed 1 KiB IRAM reservation.
