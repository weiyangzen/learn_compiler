# Research: sources/bpf-next/drivers/nfc/microread/microread.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/microread.c`
- Purpose: common HCI logic for Inside Secure microread chipsets. It defines proprietary gates/pipes/events/commands, translates polling and data exchange requests into HCI traffic, parses discovered targets, and handles target-mode/P2P events.
- Important symbols: large protocol constant tables; `microread_gates[]`; lifecycle `microread_probe()/remove()`; HCI ops `microread_open()`, `microread_hci_ready()`, `microread_start_poll()`, `microread_im_transceive()`, `microread_tm_send()`, `microread_event_received()`, plus async callback state in `struct microread_info`.
- Integration/risk/study notes: this is the protocol brain shared by I2C and MEI transports. It assumes at most one tracked async exchange via `async_cb_*` fields. Several parsers read fixed offsets from `skb->data` based on gate type with limited length validation, so malformed controller frames could stress bounds assumptions.
