# Research: sources/bpf-next/drivers/ata/ahci_mvebu.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_mvebu.c`
- Purpose: Marvell EBU SoC glue that configures MBUS windows/vendor registers and works around a PxFBS reset erratum by overriding engine stop behavior.
- Important symbols/config: `struct ahci_mvebu_plat_data` selects `plat_config` and optional `AHCI_HFLAG_SUSPEND_PHYS`. `ahci_mvebu_armada_380_config()` sets DRAM windows and “regret” mode; `ahci_mvebu_armada_3700_config()` toggles a vendor bit. `ahci_mvebu_stop_engine()` preserves `PORT_FBS`.
- Dependencies/integration: uses `mv_mbus_dram_info()`, `ahci_platform_*`, and the generic platform port ops except for `hpriv->stop_engine`. OF match chooses per-SoC platform data.
- Risks/quirks: the stop-engine override is critical for PMP/FBS hot-swap erratum handling; breaking it risks silent PMP issues. Armada 380 probe can fail if MBUS DRAM info is unavailable.
- Study notes: this file is valuable for seeing how `ahci_host_priv` callback overrides are used to patch generic engine control without forking the rest of the stack.
