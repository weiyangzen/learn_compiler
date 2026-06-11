# Research: sources/bpf-next/include/uapi/linux/can.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can.h`
Base SocketCAN UAPI header defining CAN/CAN FD/CAN XL identifiers, frame layouts, socket address shape, and basic filter semantics. Important symbols are the flag/mask constants (`CAN_EFF_FLAG`, `CAN_RTR_FLAG`, `CAN_ERR_FLAG`, `CAN_SFF_MASK`, etc.), frame structs (`can_frame`, `canfd_frame`, `canxl_frame`), protocol numbers (`CAN_RAW`, `CAN_BCM`, `CAN_ISOTP`, `CAN_J1939`), and `struct sockaddr_can`/`struct can_filter`. Dependencies are `linux/types.h`, `linux/socket.h`, and `linux/stddef.h`; it is the base ABI consumed by all higher CAN protocol headers in this group. Risks center on layout compatibility and mixed-frame handling: `can_frame` and `canfd_frame` intentionally overlap, CAN XL uses the same initial slot differently, and code must respect MTU constants and flag bits rather than infer frame type from size alone.
