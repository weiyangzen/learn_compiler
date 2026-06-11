# Research: sources/bpf-next/include/net/bluetooth/hci_drv.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci_drv.h`
- Purpose: generic driver-command/control plane layered on top of HCI devices.
- Important symbols: driver command/event headers `hci_drv_cmd_hdr` / `hci_drv_ev_hdr`; event payloads for command status/complete; common opcode `HCI_DRV_OP_READ_INFO`; `struct hci_drv_handler` and `struct hci_drv`; dispatcher helpers `hci_drv_cmd_status()`, `hci_drv_cmd_complete()`, `hci_drv_process_cmd()`.
- Dependencies/integration: extends `struct hci_dev` with a driver-specific command namespace. Includes both Bluetooth core types and HCI protocol definitions.
- Risks/study notes: marked with 2025 copyright, so this looks newer than surrounding BlueZ headers. `specific_handlers` are intentionally driver-defined by OGF, so compatibility depends on exact per-driver command tables.
