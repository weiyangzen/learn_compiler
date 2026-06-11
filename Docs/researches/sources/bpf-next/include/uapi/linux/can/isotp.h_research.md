# Research: sources/bpf-next/include/uapi/linux/can/isotp.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/isotp.h`
Defines socket options and per-socket configuration structs for ISO-TP over CAN. Key symbols are `SOL_CAN_ISOTP`, sockopt IDs (`CAN_ISOTP_OPTS`, `CAN_ISOTP_RECV_FC`, `CAN_ISOTP_LL_OPTS`, etc.), option structs (`can_isotp_options`, `can_isotp_fc_options`, `can_isotp_ll_options`), behavior flags (`CAN_ISOTP_LISTEN_MODE`, `CAN_ISOTP_EXTEND_ADDR`, `CAN_ISOTP_WAIT_TX_DONE`, etc.), and default constants including the sentinel `CAN_ISOTP_FRAME_TXTIME_ZERO`. Dependency is `linux/can.h`; integration is userspace transport configuration layered on SocketCAN. Risk is semantic rather than structural: several zero values mean “leave unchanged” or protocol-specific defaults rather than literal zero behavior, so callers must follow the comment contract carefully.
