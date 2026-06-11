# Research: sources/bpf-next/drivers/net/can/usb/mcba_usb.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/mcba_usb.c`
- Purpose: SocketCAN USB driver for the Microchip CAN BUS Analyzer Tool, using fixed-size 19-byte command records over USB bulk endpoints.
- Important protocol surface: packed message layouts (`mcba_usb_msg_can`, keepalive USB/CAN frames, bitrate/termination/fw-version commands) define a simple binary protocol; RX URBs can contain multiple fixed-size messages concatenated.
- Important symbols: `mcba_priv` owns anchors, echo SKBs, free-TX-context accounting, cached error counters, and keepalive-derived state; `mcba_usb_get_free_ctx()` / `mcba_usb_free_ctx()` implement a small TX context pool guarded only by sentinel values plus an atomic free-count.
- Integration role: registers one CAN netdev, maps USB endpoints in probe, starts RX URBs immediately after registration, and uses keepalive frames to discover firmware versions, current termination, bitrate feedback, and coarse controller state.
- CAN support model: only classic CAN is visible here; bittiming is not computed from timing segments but selected from a fixed bitrate table and pushed as a kbit/s command; termination is toggled via a dedicated command.
- Risks/study notes: state/error handling is coarse and driven by keepalive traffic rather than explicit event frames; there is no hardware timestamp integration; TX context allocation/free is lightweight but not obviously lock-protected beyond atomic count, so study concurrent access assumptions carefully.
