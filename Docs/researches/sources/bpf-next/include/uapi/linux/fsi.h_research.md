# Research: sources/bpf-next/include/uapi/linux/fsi.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fsi.h`
- Purpose: UAPI for IBM FSI SCOM raw access and SBEFIFO timeout control.
- Important symbols: `struct scom_access`, interface error bits `SCOM_INTF_ERR_*`, PIB status codes `SCOM_PIB_*`, check/reset flags, and ioctls `FSI_SCOM_CHECK/READ/WRITE/RESET` plus SBEFIFO timeout setters.
- Dependencies/integration/risk: simple ioctl header over `<linux/types.h>` and `<linux/ioctl.h>`; intended for low-level tools needing raw hardware status instead of Linux error translation. Study note: comments explicitly say unknown future `intf_errors` bits must be treated as errors.
