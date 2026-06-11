# Research: sources/bpf-next/include/uapi/linux/can/gw.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/can/gw.h`
UAPI for CAN gateway/router netlink configuration. Important definitions are `struct rtcanmsg`, gateway type enums, rtnetlink attribute IDs (`CGW_MOD_AND`, `CGW_FILTER`, `CGW_CS_CRC8`, `CGW_FDMOD_SET`, etc.), frame modification structs (`cgw_frame_mod`, `cgw_fdframe_mod`), and checksum parameter structs (`cgw_csum_xor`, `cgw_csum_crc8`). Dependency is `linux/can.h`; integration is with rtnetlink-based configuration of CAN frame rewriting and forwarding. Main risk is ABI packing and attribute encoding: several structs are explicitly `packed`, attribute payloads are linear buffers, and the comments warn against sending compiler-padded versions.
