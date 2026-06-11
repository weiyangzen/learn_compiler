# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-nxp-s32g.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-nxp-s32g.c`
NXP S32G RC glue driver that owns controller-side LTSSM enable, parses child PCI port nodes for PHYs and `num-lanes`, configures ACE/coherency boundaries, enables ATU-based MSG TLP support, and hooks into runtime PM plus generic suspend/resume. Important symbols are `s32g_init_pcie_controller()`, `s32g_pcie_reset_mstr_ace()`, PHY bring-up/teardown helpers, and `pp->use_atu_msg = true`. Integration-wise it is a host-only adapter with strong concern for SoC coherency behavior; risks are the hard-coded DDR boundary assumption for coherency filtering, one-root-port-only `num-lanes` parsing note, and failure cleanup that deletes port list state after PHY issues.
