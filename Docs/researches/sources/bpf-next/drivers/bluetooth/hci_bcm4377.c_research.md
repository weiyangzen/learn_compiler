# Research: sources/bpf-next/drivers/bluetooth/hci_bcm4377.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_bcm4377.c`
- Purpose: PCIe HCI driver for Broadcom 4377/4378/4387/4388 that talks to firmware via DMA-backed “Converged IPC” rings instead of UART.
- Important symbols: `struct bcm4377_context`, `struct bcm4377_ring_state`, `struct bcm4377_transfer_ring`, and `struct bcm4377_completion_ring` describe the ABI shared with firmware; `bcm4377_enqueue()` posts ring entries; `bcm4377_irq()` consumes completion rings and boot/RTI state changes; `bcm4377_boot()` loads `.bin`; `bcm4377_setup_rti()` publishes the shared-memory context; `bcm4377_hci_open/close/setup/send_frame()` expose the device to Bluetooth core.
- Configuration and match data: `bcm4377_hw_variants[]` encodes per-chip MMIO window layout, OTP offset, errata quirks, ASPM handling, and calibration/PTB upload callbacks; DMI/OF provide `board_type`; firmware naming derives from chip ID, OTP `stepping`, OTP `vendor`, and board type.
- Dependencies: PCI/MSI/DMA APIs, firmware loading, DMI/OF, Bluetooth core, and synchronous HCI commands for calibration/PTB/BDADDR operations.
- Integration role: Initializes PCI config windows, parses OTP to identify board/vendor/stepping, boots firmware, establishes RTI/control rings, then creates HCI/ACL/SCO tx/rx rings used directly by `hci_dev`.
- Risks: ABI is reverse-engineered and partially “hardcoded in firmware”; many fields are marked unknown and assumptions are encoded as constants. Ring handling is concurrency-sensitive, uses generation-tagged message IDs, and can fail badly on stale/invalid completions. A wrong firmware blob, board type, or DMA window assumption will block boot.
- Study notes: The control path is split into three phases: PCI/window setup, firmware boot/RTI bring-up, then ring creation on `hci_open()`. The event/ack separation and “virtual” vs mapped D2H rings are the key design concepts to trace first.
