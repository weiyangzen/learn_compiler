# Research: sources/bpf-next/drivers/pci/controller/pcie-hisi-error.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-hisi-error.c`
- Purpose: ACPI/GHES-based error handler for HiSilicon HIP PCIe controller errors, with optional automatic port recovery for recoverable events.
- Important symbols: `hisi_pcie_sec_guid` identifies vendor GHES records; `struct hisi_pcie_error_data` mirrors firmware payload fields and validity bitmap; `HISI_PCIE_PORT_ID/Core` macros translate firmware port numbering into the ACPI reset method’s expected arguments.
- Error intake: `hisi_pcie_notify_error()` filters GHES notifications by GUID and by the device’s `socket` property, then hands matching records to `hisi_pcie_handle_error()`.
- Logging/recovery: `hisi_pcie_handle_error()` prints only fields whose validity bits are set, dumps up to 33 `ERR_MISC_*` registers, and if severity is `recoverable` invokes `hisi_pcie_port_do_recovery()`.
- Recovery flow: locate the ACPI PCI root bridge, resolve the root-port `pci_dev` from segment/bus/devfn, hot-remove it, invoke ACPI method `RST` through `hisi_pcie_port_reset()`, sleep 1 second per PCIe reset timing guidance, then rescan the root bus.
- Integration: probe only registers an APEI/GHES vendor-record notifier via `devm_ghes_register_vendor_record_notifier()`. Matching is ACPI-only (`HISI0361`).
- Risks/study notes: recovery assumes the firmware’s port identifier maps cleanly onto a root-port slot and that ACPI `RST` exists and succeeds. There is no throttling or deduplication around repeated GHES notifications, so repeated recoverable errors could cause repeated hot-remove/rescan cycles.
