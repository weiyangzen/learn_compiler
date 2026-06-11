# Research: sources/bpf-next/include/uapi/linux/virtio_bt.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_bt.h`
- Purpose: virtio Bluetooth device configuration ABI.
- Important symbols: feature bits `VIRTIO_BT_F_VND_HCI`, `...MSFT_EXT`, `...AOSP_EXT`, `...CONFIG_V2`; enums for config type/vendor; config structs `virtio_bt_config` and `virtio_bt_config_v2`.
- Dependencies/integration: depends on `linux/virtio_types.h`; this is a small transport config contract rather than a full command protocol.
- Risks/study notes: v1 and v2 config layouts differ in alignment/padding, and feature bit `VIRTIO_BT_F_CONFIG_V2` must gate which layout is interpreted.
