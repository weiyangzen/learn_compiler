# Research: sources/bpf-next/drivers/nfc/nxp-nci/core.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/core.c`
- Purpose: generic NXP NCI core that binds a transport-specific PHY to the Linux NCI subsystem.
- Important symbols: `NXP_NCI_HDR_LEN`, protocol mask `NXP_NCI_NFC_PROTOCOLS`, mode-changing ops `nxp_nci_open/close/send()`, notification handlers for PLL unlock and TXLDO failure, `nxp_nci_probe()/remove()`.
- Dependencies: NCI core, transport `nxp_nci_phy_ops`, and firmware worker state from `nxp-nci.h`.
- Integration role: allocates/registers `nci_dev`, tracks cold/NCI/FW mode, exposes firmware download through `nxp_nci_fw_download`, and passes transport reads/writes through the NCI stack.
- Risks: `nxp_nci_open()` and `nxp_nci_close()` update `info->mode` unconditionally even if `phy_ops->set_mode()` fails, which can leave software state inconsistent with hardware state. Removal special-cases in-progress firmware work and forces completion.
- Study notes: `core_ops` only installs two vendor-specific notifications, both surfaced as diagnostic errors rather than recovery actions.
