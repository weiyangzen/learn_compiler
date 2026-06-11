# Research: sources/bpf-next/drivers/staging/greybus/greybus_authentication.h

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/greybus_authentication.h`
- Purpose: userspace ABI header for Greybus component authentication (CAP) character-device ioctls.
- Important symbols/configuration: maximum payload sizes (`CAP_CERTIFICATE_MAX_SIZE`, `CAP_SIGNATURE_MAX_SIZE`), certificate/authentication class constants, result codes, packed ioctl structs, and ioctl numbers under `CAP_IOCTL_BASE`.
- Dependencies/integration: pure ABI header using `<linux/ioctl.h>` and `<linux/types.h>`; consumed by userspace and CAP driver code not shown here.
- Risks: fixed-size embedded buffers make ABI simple but expensive; userspace must inspect `result_code` and returned lengths instead of assuming buffers are fully populated.
- Study notes: this file documents external ABI, not internal protocol plumbing.
