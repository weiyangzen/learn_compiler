# Research: sources/bpf-next/include/linux/can/length.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/length.h`
Purpose: calculates CAN/CAN-FD on-wire frame lengths and provides DLC/length conversion helpers. Important symbols are the frame-header/CRC/footer bit constants, `can_frame_bits()`, `can_frame_bytes()`, `CAN*_FRAME_LEN_MAX`, classical CAN DLC helpers, and exported FD conversion functions. Dependencies are CAN frame definitions and generic math macros; integration role is policy/utility logic for timing, queueing, and MTU handling. Risk/study note: macros do no sanitization of `data_len`, and remote classical CAN frames are special-cased only in `can_skb_get_data_len()` elsewhere.
