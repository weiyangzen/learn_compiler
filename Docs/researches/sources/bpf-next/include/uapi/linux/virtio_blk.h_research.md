# Research: sources/bpf-next/include/uapi/linux/virtio_blk.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_blk.h`
- Purpose: virtio block device ABI including config space, request headers, discard/write-zeroes, and zoned block extensions.
- Important symbols/configuration: feature bits `VIRTIO_BLK_F_*`; packed `virtio_blk_config`; request header `virtio_blk_outhdr`; command opcodes `VIRTIO_BLK_T_*`; zoned structs (`virtio_blk_zone_descriptor`, `virtio_blk_zone_report`) and status codes `VIRTIO_BLK_S_*`.
- Dependencies/integration: depends on `linux/types.h`, `virtio_ids.h`, `virtio_config.h`, `virtio_types.h`; legacy fields/opcodes are conditionally exposed through `VIRTIO_BLK_NO_LEGACY`.
- Risks/study notes: request semantics mix bitflags and absolute opcodes, so callers must distinguish “direction bits” from standalone commands; config fields are feature-gated, and zoned-device support adds new status/error paths that older drivers must ignore unless negotiated.
