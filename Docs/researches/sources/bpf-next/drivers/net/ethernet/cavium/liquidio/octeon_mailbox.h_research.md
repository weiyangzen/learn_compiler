# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.h`
- Purpose: defines LiquidIO mailbox protocol constants, message encoding, mailbox state, callback signature, and public mailbox APIs.
- Important symbols: `union octeon_mbox_message` packs `type`, `resp_needed`, `cmd`, `len`, and 6 parameter bytes into one `u64`; `struct octeon_mbox_cmd` carries payload words, queue number, receive status, and optional callback; `struct octeon_mbox` stores transport registers and current request/response state.
- Protocol/config: handshake constants are `OCTEON_PFVFSIG`, `OCTEON_PFVFACK`, `OCTEON_PFVFERR`; commands include VF activation, FLR request, MAC-address change, and VF stats fetch; mailbox payload capacity is `OCTEON_MBOX_DATA_MAX` 64-bit words.
- Dependencies/integration: requires `struct octeon_device`, Cavium workqueue types, MMIO mailbox registers, and the C file’s polling/state-machine logic.
- Risks: `union` bitfields assume consistent compiler/layout on supported kernel targets; `enum octeon_mbox_state` is used as a bitmask even though declared as an enum, so callers must preserve flag composition carefully.
- Study notes: read this header together with `octeon_mailbox.c`; the state names are the clearest guide to legal request/response transitions.
