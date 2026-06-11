# Research: sources/bpf-next/drivers/bluetooth/btintel_pcie.c

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btintel_pcie.c`
Purpose: Intel Bluetooth PCIe transport driver. It owns PCIe device discovery, BAR/DMA/MSI-X setup, TX/RX ring management, boot-stage/alive-interrupt handling, transport-specific event framing, error recovery, PM D0/D3 transitions, and PCIe-specific coredump/trace extraction.

Important symbols/configuration:
- PCI ID table `btintel_pcie_table` limits support to a small set of recent Intel parts.
- TX/RX path uses shared-memory rings: `tfd`, `urbd0`, `frbd`, `urbd1`, `rfh_hdr`, plus IA arrays in `struct btintel_pcie_data`.
- Boot/alive state machine is encoded by `alive_intr_ctxt` values (`BTINTEL_PCIE_ROM`, `...FW_DL`, `...INTEL_HCI_RESET1/2`, `...D0`, `...D3`) and processed in `btintel_pcie_msix_gp0_handler()`.
- Setup path is `probe -> config_pcie -> alloc -> enable_bt -> start_rx -> setup_hdev`; HCI setup later calls `btintel_pcie_setup()`/`btintel_pcie_setup_internal()`, which hand off firmware logic to common Intel TLV code.
- Error handling/recovery centers on `btintel_pcie_dump_debug_registers()`, `btintel_pcie_read_hwexp()`, `btintel_pcie_dump_traces()`, `btintel_pcie_reset_bt()`, async `btintel_pcie_reset()`, and per-BDF retry tracking in `btintel_pcie_dev_recovery`.
- PM transitions use `btintel_pcie_set_dxstate()` and boot-stage polling via GP0 interrupts; hibernate/freeze force reset-and-redownload behavior on resume.

Dependencies:
- PCI, DMA pool/coherent allocation, MSI-X, workqueues, wait queues, devcoredump, and common Intel helpers from `btintel.c`/`btintel.h`.
- Register layout and DMA descriptor definitions come from `btintel_pcie.h`.

Integration role:
- Exposes an `hci_dev` with PCI transport semantics: custom `send`, `setup`, `reset`, `hw_error`, `wakeup`, and HCI driver command support.
- Reuses common Intel firmware/version/download/event logic but overrides event handling where PCIe requires D0 transition and 4-byte packet typing.

Risks:
- Ring and completion code is timing-sensitive; IA pointer corruption or missed interrupts would stall TX/RX.
- `btintel_pcie_send_sync()` mutates alive context and waits on both TX completion and GP0 interrupts; mismatch between firmware behavior and expected context transitions can deadlock setup/reset.
- Recovery is intentionally invasive: unregister/re-register HCI device and reset PCI function asynchronously. That reduces brick risk but increases statefulness and race surface.
- There is duplicated `#define BTINTEL_PCIE_MAGIC_NUM`, harmless but sloppy.
- Many debug/coredump paths assume device memory format and sizes based on CNVi family IDs; wrong family mapping would produce invalid dumps.

Study notes:
- Best reading order: descriptor/DMA allocation, MSI-X handlers, send/recv framing, `enable_bt()`, then `setup_internal()`.
- The common Intel boot code relies on PCIe transport to clear `INTEL_WAIT_FOR_D0`; that handoff happens in `btintel_pcie_recv_event()` and GP0 handling.
- Transport packet type is 4 bytes, not 1 byte like normal HCI transports; that distinction explains most send/recv special casing.
