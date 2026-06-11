# Research: sources/bpf-next/include/uapi/linux/hsi/cs-protocol.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hsi/cs-protocol.h`
Purpose: Character-device ABI for Nokia/HSI cmt-speech transport, including command words, buffer mmap layout, and ioctls.
Important symbols: `CS_CMD()` encoding and related event IDs, feature flags `CS_FEAT_*`, states `CS_STATE_*`, buffer/layout structs `cs_buffer_config`, `cs_timestamp`, `cs_mmap_config_block`, and ioctls `CS_GET_STATE`, `CS_SET_WAKELINE`, `CS_CONFIG_BUFS`.
Dependencies/integration: Includes `<linux/types.h>` and `<linux/ioctl.h>`; intended for `/dev/cmt_speech` plus `mmap()`-based shared-buffer operation.
Risks/study notes: The command encoding splits command/domain into high bits, which userspace must decode manually. `cs_mmap_config_block` documents a shared-memory ABI, making offset correctness critical.
