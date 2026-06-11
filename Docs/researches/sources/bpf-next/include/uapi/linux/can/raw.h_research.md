# Research: sources/bpf-next/include/uapi/linux/can/raw.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/raw.h`
Socket option UAPI for raw CAN sockets. Important pieces are `SOL_CAN_RAW`, socket option enum (`CAN_RAW_FILTER`, `CAN_RAW_ERR_FILTER`, `CAN_RAW_FD_FRAMES`, `CAN_RAW_XL_FRAMES`, `CAN_RAW_XL_VCID_OPTS`, etc.), `SCM_CAN_RAW_ERRQUEUE`, and `struct can_raw_vcid_options` with its flag bits. Dependency is just `linux/can.h`; integration is straightforward raw-frame filtering and frame-type enablement on PF_CAN sockets. Risk is feature mismatch across CAN generations: code enabling FD/XL or VCID filtering must also handle peers/kernels that only support classical CAN behavior.
