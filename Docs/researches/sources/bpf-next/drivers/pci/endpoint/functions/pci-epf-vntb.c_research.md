# Research: sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-vntb.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-vntb.c`
- Purpose: EPF NTB variant that bridges a real PCIe RC to a virtual NTB device inside the endpoint system, combining an endpoint-function driver, a synthetic PCI bus/device, and an `ntb_dev` implementation.
- Important symbols/config: local state lives in `struct epf_ntb`; control ABI is its own `struct epf_ntb_ctrl`; BAR roles are `BAR_CONFIG`, `BAR_DB`, `BAR_MW1..4`; configfs exposes standard NTB sizing plus `vbus_number`, `vntb_pid`, `vntb_vid`, and explicit BAR assignments.
- Dependencies/integration: uses EPC/EPF APIs for BAR programming and outbound windows, `pci-ep-msi` for MSI-backed doorbells, `ntb_register_device()` for the virtual NTB side, and a minimal virtual PCI bus (`pci_space`, `vpci_ops`, `vpci_scan_bus()`) so a local PCI driver can bind.
- Risks/study notes: MW configuration does not validate `reg->size` against `mws_size[]`; interrupt setup requests a fixed 16 MSIs regardless of configured `db_count`; `vntb_epf_peer_db_set()` computes an MSI number with extra `+1` adjustments, which looks easy to get wrong; doorbells can fall back from MSI-backed delivery to polled memory writes, so behavior and latency differ materially by platform capability.
