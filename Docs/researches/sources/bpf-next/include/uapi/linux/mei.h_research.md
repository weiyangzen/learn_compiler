# Research: sources/bpf-next/include/uapi/linux/mei.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mei.h`
- Purpose: UAPI for Intel MEI character-device IOCTLs used to connect a file descriptor to a firmware client, enable notifications, and optionally use tagged channels.
- Important symbols/deps: Depends on `mei_uuid.h`; core IOCTLs are `IOCTL_MEI_CONNECT_CLIENT`, `IOCTL_MEI_NOTIFY_SET`, `IOCTL_MEI_NOTIFY_GET`, and `IOCTL_MEI_CONNECT_CLIENT_VTAG`; main data structs are `mei_client`, `mei_connect_client_data`, and vtag variants.
- Integration/risk/study notes: The connect IOCTLs use unions for in/out payload reuse, so caller interpretation depends on ioctl direction/state; tagged-channel support is optional and explicitly may return `-EOPNOTSUPP`; study the UUID/vtag connect flow and the lifetime rule that channel binding persists until `close()`.
