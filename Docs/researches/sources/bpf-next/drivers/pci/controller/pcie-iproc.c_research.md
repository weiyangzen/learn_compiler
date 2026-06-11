# Research: sources/bpf-next/drivers/pci/controller/pcie-iproc.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-iproc.c`
- Purpose: shared iProc PCIe host implementation used by both BCMA and platform wrappers, covering register-layout selection, config-space access, reset/link sequencing, OB/IB mapping, MSI steering, and host enumeration.
- Important symbols/configuration: register offset tables (`iproc_pcie_reg_*`) and map tables (`paxb*_ob_map`, `paxb_v2_ib_map`) describe per-revision hardware. `iproc_pcie_rev_init()` converts `iproc_pcie_type` into enabled behaviors such as `ep_is_internal`, `iproc_cfg_read`, `has_apb_err_disable`, `need_msi_steer`, and mapping capabilities.
- Config access: root-complex config uses indirect registers; endpoint config uses `IPROC_PCIE_CFG_ADDR/DATA`. `iproc_pcie_config_read()` implements a retry workaround for `CFG_RETRY_STATUS` and patches broken PAXC capability chains in `iproc_pcie_fix_cap()`. It also rejects reads of unconfigured PFs on affected PAXC parts by spotting stale device ID `0x168e`.
- Address translation: `iproc_pcie_setup_ob()` partitions MEM windows across OARR/OMAP windows according to controller-supported sizes; `iproc_pcie_setup_ib()` maps `dma_ranges` into IARR/IMAP regions, requiring exact size/type/alignment matches from the hardware tables.
- MSI: `iproc_pcie_msi_enable()` finds the MSI node from `msi-parent`/`msi-map`, optionally steers to GICv3 ITS for PAXB_V2/PAXC_V2, then tries to instantiate the internal iProc MSI controller. `iproc_pcie_paxc_v2_msi_steer()` can also disable broken MSI parsing via early fixups.
- Bring-up/lifecycle: `iproc_pcie_setup()` initializes/powers the PHY, pulses PERST, clears stale mappings, optionally programs OB/IB windows, checks link and RC mode, enables INTx, optionally enables MSI, then calls `pci_host_probe()`. Remove shuts down root bus, MSI, and PHY. Early PCI fixups repair bridge class/MPSS and disable problematic parsing on specific device IDs.
- Risks/study notes: the mapping code is strict and can fail on fragmented or non-power-of-two resource layouts. `CFG_RETRY_STATUS` can theoretically collide with real config data, and the retry workaround only partially distinguishes that case. Many safety properties on PAXC/PAXC_V2 depend on silicon-specific quirks rather than generic PCI behavior, so reading the fixups alongside `iproc_pcie_rev_init()` is useful.
