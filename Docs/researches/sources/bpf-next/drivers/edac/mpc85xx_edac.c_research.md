# Research: sources/bpf-next/drivers/edac/mpc85xx_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/mpc85xx_edac.c`
- Purpose: Freescale MPC85xx EDAC driver umbrella. It covers PCI/PCIe controller errors, L2 cache ECC errors, and delegates DRAM controller support to `fsl_mc_err_probe/remove`.
- Important symbols/config:
  - `edac_op_state` selects poll vs interrupt mode and is normalized in probe/init.
  - PCI path (`CONFIG_PCI`): `mpc85xx_pci_check()`, `mpc85xx_pcie_check()`, `mpc85xx_pci_isr()`, `mpc85xx_pci_err_probe()`.
  - L2 path: sysfs injection attributes (`inject_data_hi/lo`, `inject_ctrl`), `mpc85xx_l2_check()`, `mpc85xx_l2_isr()`, `mpc85xx_l2_err_probe()`.
  - Driver tables: OF matches for L2 and memory controller, plus `drivers[]` registered by `platform_register_drivers()`.
- Dependencies: platform bus, OF resource/IRQ lookup, EDAC core (`edac_pci_*`, `edac_device_*`), big-endian MMIO helpers, and external Freescale DDR EDAC support via `fsl_ddr_edac.h`.
- Integration role: registers multiple platform drivers from one module; L2 and PCI errors become EDAC events, while memory-controller handling is deferred to another implementation.
- Risks:
  - `orig_pci_err_cap_dr`, `orig_pci_err_en`, and `orig_l2_err_disable` are global, so multiple devices would share saved register state.
  - L2 injection sysfs uses `isdigit(*data)` + `simple_strtoul()`, which is permissive and legacy.
  - Probe paths adjust resources by fixed `0xe00` offsets, so correctness depends on hardware register layout matching assumptions.
- Study notes: the file mixes three subdrivers; when reading it, separate PCI, L2, and MC flows first.
