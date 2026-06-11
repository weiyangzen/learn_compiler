# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier-ep.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier-ep.c`
- Purpose: UniPhier endpoint controller driver on top of DWC EP, with SoC-specific glue for Pro5 and NX1 hardware variants.
- Important symbols/configuration: `struct uniphier_pcie_ep_priv` stores common resources and a pointer to `struct uniphier_pcie_ep_soc_data`, which provides SoC-specific `init`, `wait`, `has_gio`, and EPC feature definitions. EP interrupt generation is custom: `uniphier_pcie_ep_raise_intx_irq()` pulses a bit for `PCL_INTX_WIDTH_USEC`, while MSI uses `PCL_APP_MSI0/1`.
- Dependencies: DWC EP core, clocks/resets, optional PHY, SoC link-glue MMIO, and variant-specific DT compatible selection. Pro5 uses separate GIO clock/reset; NX1 uses PERST and AUX power glue plus a PIPE-clock wait.
- Integration role: Probe maps the link block, acquires clocks/resets/PHY, enables platform resources, initializes DWC EP, programs registers, and notifies EPC. Link training enable/disable is simple LTSSM bit control via DWC ops.
- Risks: No remove callback is present, so teardown relies on builtin driver lifetime. Error paths after successful `uniphier_pcie_ep_enable()` do not disable hardware if later DWC init fails. IRQ support is limited to INTx/MSI, with no MSI-X capability.
- Study notes: The variant table cleanly shows how feature alignment and BAR support differ by SoC without duplicating the whole driver.
