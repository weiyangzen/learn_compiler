# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_hydra.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_hydra.c`
- Purpose: backend implementation for “Hydra”/Minihydra-family Kvaser devices, including channel-to-HE routing, extended command support, CAN FD support, capability discovery, and command parsing.
- Important protocol surface: Hydra uses fixed/extended command layouts (`struct kvaser_cmd`, `struct kvaser_cmd_ext`) with HE source/destination addressing packed across `he_addr` and `transid`; many `__packed` structs define exact firmware ABI for card info, software details, capability queries, busparams, RX/TX/ACK frames, and error/state events.
- Important symbols: `kvaser_usb_hydra_get_next_transid()` allocates transaction IDs; `kvaser_usb_hydra_map_channel()` resolves firmware HE addresses; `kvaser_usb_hydra_read_bulk_callback()` handles potentially fragmented extended commands; `kvaser_usb_hydra_frame_to_cmd[_ext/_std]()` encodes outgoing classic CAN or CAN FD frames.
- Integration role: supplies `kvaser_usb_hydra_dev_ops` consumed by the core. It chooses `dev->cfg` based on firmware flags (`kcan`, `flexc`, `rt`), advertises ctrlmodes/capabilities, manages start/stop/flush completions, and converts firmware events into SocketCAN state/error frames with hardware timestamps.
- State/error handling: uses firmware bus status plus error counters to derive Linux CAN states, handles one-shot failures (`OSM_NACK`, arbitration lost), updates `bec`, and triggers `can_bus_off()` / restart accounting.
- Risks/study notes: command fragmentation and leftover buffering are core to correctness; HE mapping must complete before channel traffic makes sense; capability and clock-mode interpretation comes from firmware flags, so a bad flag decode would impact both CAN FD enablement and timestamp conversion.
