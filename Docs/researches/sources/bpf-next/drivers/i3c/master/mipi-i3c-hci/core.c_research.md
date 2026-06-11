# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/core.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/core.c`
- Purpose: main HCI platform driver and bridge to `struct i3c_master_controller_ops`.
- Important symbols/config: register definitions for HCI core space; `i3c_hci_ops`; PM entry points `i3c_hci_rpm_suspend()` / `i3c_hci_rpm_resume()`; probe/remove and OF/ACPI/platform ID tables.
- Core flow: `i3c_hci_init()` reads version/capabilities, maps DAT/DCT/RHS/PIO/EXTCAPS sections, parses extended caps, selects command formatter (`CMD_SIZE` -> v1/v2), applies quirks, then resets and selects DMA or PIO I/O backend.
- Transfer integration: `i3c_hci_send_ccc_cmd()`, `i3c_hci_i3c_xfers()`, `i3c_hci_i2c_xfers()` allocate `hci_xfer` arrays, delegate descriptor construction to `hci->cmd`, set ROC/TOC, submit through `i3c_hci_process_xfer()`, and translate HCI responses back into I3C core results.
- Device-table integration: attach/detach paths allocate per-device private data, and for v1 also allocate/free DAT entries and program static/dynamic addresses plus IBI-related DAT flags.
- Risks/study notes: `i3c_hci_rpm_resume()` unconditionally calls `mipi_i3c_hci_dat_v1.restore(hci)`, so correct behavior depends on that routine tolerating uninitialized state on non-v1 hardware; timeout handling treats a dequeue failure as hard timeout but a successful dequeue after timeout as success; shared-IRQ handling is careful via `irq_inactive`.
