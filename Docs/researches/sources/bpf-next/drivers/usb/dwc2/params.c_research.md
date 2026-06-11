# Research: sources/bpf-next/drivers/usb/dwc2/params.c

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc2/params.c`
- Purpose: parameter policy layer. It reads hardware capability registers and firmware properties, applies SoC-specific quirks/defaults, validates requested settings against actual IP capabilities, and finalizes `hsotg->params`.
- Important symbols: per-platform setup callbacks like `dwc2_set_bcm_params()`, `dwc2_set_his_params()`, `dwc2_set_stm32mp15_*_params()`, etc.; match tables `dwc2_of_match_table`, `dwc2_acpi_match`, `dwc2_pci_ids`; hardware autodetect pipeline `dwc2_get_hwparams()`; defaults/validation flow `dwc2_set_default_params()`, `dwc2_get_device_properties()`, `dwc2_check_params()`, `dwc2_init_params()`.
- Configuration-sensitive behavior: depends on `dr_mode`, IP revision (`snpsid`), hardware config registers (`GHWCFG*`), DT/ACPI/PXI match data, PHY bus width, and properties like `disable-over-current`, FIFO size overrides, and OTG caps. Host/gadget defaults split based on current dual-role mode.
- Dependencies: consumes `hw.h` register fields, platform match infrastructure, OF/ACPI/PCI device tables, USB speed/OTG helpers, and several `core.h` helpers (`dwc2_force_mode`, `dwc2_is_fs_iot`, `dwc2_hsotg_tx_fifo_count`, etc.).
- Integration role: this file defines the knobs later consumed by interrupt, queue, platform, host, and gadget code. Examples from visible files: `host_dma`, `dma_desc_enable`, `host_support_fs_ls_low_power`, FIFO sizes, `power_down`, and STM32 ID/VBUS detection all originate here.
- Risks: ordering matters. `dwc2_get_hwparams()` must happen after reset; SoC callbacks can override autodetected defaults; validation may silently coerce invalid settings back to supported values. There is a visible bug-shaped detail in `dwc2_set_param_phy_type()`: it conditionally assigns `DWC2_PHY_TYPE_PARAM_FS` for FS-IOT, then unconditionally overwrites with `val`.
- Study notes: separate the three layers mentally: hardware readout, generic defaults, board-specific overrides. The match tables plus `dwc2_init_params()` give the full parameter provenance.
