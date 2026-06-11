# Research: sources/bpf-next/include/uapi/linux/bt-bmc.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/bt-bmc.h`
Very small ioctl UAPI for the BT BMC driver. It defines the ioctl magic `0xb1` and a single command `BT_BMC_IOCTL_SMS_ATN` via `_IO`. Dependency is only `linux/ioctl.h`, making this a narrow control-plane header rather than a data-format definition. Study note: because there is no payload struct here, semantics live entirely in driver behavior and ioctl number stability.
