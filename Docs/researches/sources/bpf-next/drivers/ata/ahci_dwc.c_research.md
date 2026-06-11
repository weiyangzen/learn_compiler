# Research: sources/bpf-next/drivers/ata/ahci_dwc.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci_dwc.c`
- Purpose: Synopsys DesignWare AHCI platform driver that adds capability validation, timer setup, per-port DMA transaction-size programming from DT, and structured platform hooks around the generic AHCI platform layer.
- Important symbols/config: DWC-specific host/port registers (`AHCI_DWC_HOST_*`, `AHCI_DWC_PORT_DMACR`). `struct ahci_dwc_plat_data` carries platform hooks/flags; `struct ahci_dwc_host_priv` persists programmed timer and `DMACR` values for resume.
- Dependencies/integration: uses `ahci_platform_get_resources()` via `ahci_dwc_get_resources()`, then `ahci_platform_enable_resources()` and `ahci_platform_init_host()`. Reads child DT nodes for per-port `snps,tx-ts-max` / `snps,rx-ts-max`.
- Risks/quirks: `ahci_dwc_check_cap()` mutates saved capabilities/port capability bits if hardware parameters say MPS/CPD/FBS are unsupported; this is subtle and affects later generic initialization. Resume depends on replaying saved `timv` and `dmacr[]` values correctly.
- Study notes: this driver is notable for separating “init once” and “reinit on resume” state, rather than recomputing from hardware. `ahci_dwc_init_dmacr()` is the main DT-to-register bridge.
