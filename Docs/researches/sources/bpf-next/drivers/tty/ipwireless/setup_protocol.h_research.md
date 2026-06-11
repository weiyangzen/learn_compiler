# Research: sources/bpf-next/drivers/tty/ipwireless/setup_protocol.h

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/setup_protocol.h`
- Purpose: wire-format definition for the device setup/configuration protocol.
- Important symbols/configuration: setup protocol version `TL_SETUP_VERSION`, timeout/retry constants, signal numbers for version query/config/open/close/info/reboot messages, driver type constants (`COMM_DRIVER`, `NDISWAN_DRIVER`), and packed message structs/unions.
- Dependencies: no external code beyond standard C layout; uses `__attribute__((__packed__))` everywhere to pin on-wire layout.
- Integration role: this is the ABI description shared with firmware/hardware setup handling elsewhere in the IPWireless stack.
- Risks: signal numbers 0-9 are explicitly reserved and “must not be reused”; structure packing and exact byte fields are critical for compatibility. Naming is inconsistent (`tl_setup_info_msgAck`, `TlSetupRebootMsgAck`, `InfoMsg` union field), so readers should not expect uniform style.
- Study notes: treat this file as protocol documentation. The receive-side union `ipw_setup_rx_msg` is the fastest way to enumerate messages the driver expects back from the card.
