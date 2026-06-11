# Research: sources/bpf-next/drivers/bluetooth/virtio_bt.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/virtio_bt.c`
- Purpose: virtio transport for Bluetooth HCI devices, with optional vendor-specific setup hooks for Zephyr, Intel, and Realtek virtual controllers.
- Important symbols/config: `struct virtio_bluetooth`; two virtqueues (`TX`, `RX`); `virtbt_rx_handle()` validates packet type/header minimums; `virtbt_probe()` inspects virtio config/features and chooses manufacturer/setup/shutdown/BDADDR callbacks.
- Dependencies/integration: relies on virtio core, `uapi/linux/virtio_bt.h`, and standard `hci_dev`; feature bits `VIRTIO_BT_F_VND_HCI`, `VIRTIO_BT_F_MSFT_EXT`, `VIRTIO_BT_F_AOSP_EXT`, `VIRTIO_BT_F_CONFIG_V2` directly affect controller capabilities exposed to the Bluetooth stack.
- Risks/study notes: RX path assumes one completed buffer per scheduled work run; packet validation is minimal but important; vendor setup is done via synchronous HCI commands, so transport readiness and queue lifecycle matter during probe/remove.
