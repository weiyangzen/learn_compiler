# Research: sources/bpf-next/include/linux/can/skb.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/skb.h`
Purpose: CAN-specific skb helpers for echo handling, allocation, ownership, and frame-type identification. Important symbols are echo APIs (`can_put_echo_skb`, `can_get_echo_skb`, `can_free_echo_skb`), allocation helpers for CAN/CAN FD/CAN XL/error frames, `can_skb_ext_*`, `can_create_echo_skb()`, and frame-shape predicates. Dependencies include skbuff, CAN frame types, and socket helpers; integration role is shared transport glue for CAN netdevice TX/RX paths. Risk/study note: frame identification relies heavily on skb length plus embedded `len/flags`, so malformed buffers can be rejected even if the payload looks plausible.
