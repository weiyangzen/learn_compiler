# Research: sources/bpf-next/drivers/nfc/nfcmrvl/nfcmrvl.h

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/nfcmrvl.h`
- Purpose: Marvell driver-wide constants, shared structs, and transport callback contract.
- Important symbols/config: private flag bits, proprietary NCI parameter IDs (`NFCMRVL_PROP_REF_CLOCK`, `NFCMRVL_PROP_SET_HI_CONFIG`), HCI mux constants, `enum nfcmrvl_phy`, `struct nfcmrvl_platform_data`, `struct nfcmrvl_private`, `struct nfcmrvl_if_ops`.
- Dependencies: `fw_dnld.h`, GPIO descriptors, NCI/NFC types.
- Integration role: defines the interface between transport files and the common core/firmware downloader.
- Risks: transport callbacks must agree on framing/headroom and on the exact type expected by `nci_update_config()`. The same `config` structure mixes generic, UART, and I2C-specific fields, so partially initialized platform data can matter.
- Study notes: `support_fw_dnld` is per-transport, not per-chip family; USB disables it explicitly while other phies enable it.
