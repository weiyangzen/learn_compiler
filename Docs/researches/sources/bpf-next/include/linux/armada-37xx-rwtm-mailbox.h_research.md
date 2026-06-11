# Research: sources/bpf-next/include/linux/armada-37xx-rwtm-mailbox.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/armada-37xx-rwtm-mailbox.h`
- Purpose: mailbox message layout for Armada 37xx rWTM BIU communication.
- Important symbols: `struct armada_37xx_rwtm_tx_msg` with `command` and `args[16]`; `struct armada_37xx_rwtm_rx_msg` with `retval` and `status[16]`.
- Dependencies/integration: type-only contract shared between mailbox driver and its users.
- Risks/study notes: layout is the ABI; no packing attributes are present, so both sides assume normal kernel C layout for these fixed-width fields.
