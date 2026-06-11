# Research: sources/bpf-next/include/uapi/linux/nsm.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/nsm.h`
Purpose: ioctl ABI for the NSM device, exposing raw request/response message exchange. Core symbols are `NSM_REQUEST_MAX_SIZE`, `NSM_RESPONSE_MAX_SIZE`, `struct nsm_iovec`, `struct nsm_raw`, and `NSM_IOCTL_RAW`; it depends on `<linux/ioctl.h>` and `<linux/types.h>`. Risks/study: the API is explicitly privileged (“only available with `CAP_SYS_ADMIN`”), and the buffer contract is entirely size/address based, so validation and bounds handling live outside this header.
