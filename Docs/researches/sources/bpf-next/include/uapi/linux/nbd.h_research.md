# Research: sources/bpf-next/include/uapi/linux/nbd.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/nbd.h`
- Purpose: Legacy ioctl and wire-format UAPI for Network Block Device setup and request/reply exchange.
- Important symbols/deps: Device ioctls `NBD_SET_SOCK` through `NBD_SET_FLAGS`; protocol opcodes `NBD_CMD_*`; server/client flags; packed network structs `nbd_request` and `nbd_reply` using big-endian fields and cookie/handle union.
- Integration/risk/study notes: This header spans both local control-plane ioctls and on-the-wire packet layout, so endian handling is central; newer userspace prefers cookies over `handle`, but the union preserves compatibility.
