# Research: sources/bpf-next/drivers/pci/pcie/Makefile

Source group: `group-002960-c35e84287b1d`
Grouped report: `Docs/researches/groups/group-002960-c35e84287b1d_research.md`

## `sources/bpf-next/drivers/pci/pcie/Makefile`
Purpose: build wiring for PCIe core/service objects under `drivers/pci/pcie`.

Important symbols/configuration:
- `pcieportdrv-y := portdrv.o rcec.o` defines the composite `pcieportdrv` object.
- `obj-$(CONFIG_PCIEPORTBUS) += pcieportdrv.o bwctrl.o` means enabling port-bus support pulls in the generic port driver and bandwidth-control support.
- Always-built here: `obj-y += aspm.o`.
- Feature-gated objects:
  - `CONFIG_PCIEAER`: `aer.o err.o tlp.o`
  - `CONFIG_CXL_RAS`: `aer_cxl_rch.o`
  - `CONFIG_PCIEAER_INJECT`: `aer_inject.o`
  - `CONFIG_PCIE_PME`: `pme.o`
  - `CONFIG_PCIE_DPC`: `dpc.o`
  - `CONFIG_PCIE_PTM`: `ptm.o`
  - `CONFIG_PCIE_EDR`: `edr.o`

Dependencies/integration:
- This is the build-level realization of `pcie/Kconfig`.
- It shows `aspm.o` is not gated by `CONFIG_PCIEPORTBUS` in this Makefile snippet, which matches the PCI core’s need for ASPM helpers even outside the port driver path.

Risks:
- Object inclusion is highly config-sensitive; understanding a runtime symbol requires checking both this file and the corresponding `CONFIG_*` in Kconfig.
- `pcieportdrv` being a multi-object composite means symbol ownership may be less obvious during navigation.

Study notes:
- Use this file as a quick “where is the implementation likely located?” index for PCIe subfeatures referenced from `pci.c`/`pci.h`.
- The separation between always-built `aspm.o` and `CONFIG_PCIEPORTBUS`-gated service drivers is an important architectural clue.
