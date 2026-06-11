# Research: sources/bpf-next/drivers/bluetooth/btusb.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/btusb.c`
- Purpose: Main generic USB Bluetooth transport driver plus a large vendor-quirk layer for Intel, Broadcom, Realtek, MediaTek, Qualcomm, Marvell, CSR, and others.
- Important symbols/config:
  - Device matching is split across `btusb_table[]` and `quirks_table[]`; `driver_info` bitflags drive behavior (`BTUSB_REALTEK`, `BTUSB_QCA_WCN6855`, `BTUSB_INTEL_COMBINED`, etc.).
  - `struct btusb_data`: central runtime state for URBs, endpoint descriptors, anchors, RX fragment reassembly, TX deferral, autosuspend, altsetting control, GPIO reset, optional vendor hooks, and QCA dump metadata.
  - Core transport paths:
    - RX: `btusb_recv_intr/bulk/isoc()`, fragment reassembly via `hci_skb_expect`, completion handlers resubmit URBs.
    - TX: `alloc_ctrl_urb()`, `alloc_bulk_urb()`, `alloc_isoc_urb()`, `submit_or_queue_tx_urb()`.
    - SCO altsetting management: `btusb_work()`, `btusb_switch_alt_setting()`, `__set_isoc_interface()`, `btusb_find_altsetting()`.
  - PM/debug/config:
    - Module params `disable_scofix`, `force_scofix`, `enable_autosuspend`, `enable_poll_sync`, `reset`.
    - Debugfs `force_poll_sync`.
    - Driver-specific HCI commands via `btusb_hci_drv`.
- Dependencies/integration:
  - Directly depends on transport-agnostic vendor helpers from `btintel.h`, `btbcm.h`, `btrtl.h`, `btmtk.h`.
  - Registers HCI callbacks differently per vendor in `btusb_probe()`: setup/reset/shutdown/set_bdaddr/recv path overrides.
  - Realtek path delegates firmware/quirks to `btrtl_setup_realtek()` and `btrtl_shutdown_realtek()`.
  - Uses USB PM, GPIO, firmware loader, devcoredump, DMI, OF IRQ/GPIO, and HCI driver-command infrastructure.
- Risks:
  - High concurrency complexity: multiple anchors, workqueues, suspend/resume state bits, and fragmented RX state can interact badly if changed carelessly.
  - Device matching is table-driven and vast; adding IDs/flags incorrectly can route a device into the wrong vendor stack.
  - Vendor-specific dump parsing is subtle:
    - Realtek: vendor event subcode `0x34`.
    - QCA: dump packets may arrive on event or ACL endpoints and are sequence-tracked.
  - USB altsetting logic for SCO/WBS is performance-sensitive and device-specific; flags like `BTUSB_ALT6_CONTINUOUS_TX` and `BTUSB_USE_ALT3_FOR_WBS` materially change packet scheduling.
- Study notes:
  - For code reading, start with `btusb_probe()`, then trace vendor-specific branches into `open`, `setup_on_usb`, RX/TX callbacks, and PM hooks.
  - The visible subset already contains three layers: generic USB HCI transport, vendor firmware/setup/reset policies, and platform quirks.
  - Pair Realtek-specific branches here with `btrtl.c`; pair Intel/QCA/MTK branches with their helper headers only as far as visible calls permit.
