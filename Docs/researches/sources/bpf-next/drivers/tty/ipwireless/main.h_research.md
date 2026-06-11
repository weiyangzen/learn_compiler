# Research: sources/bpf-next/drivers/tty/ipwireless/main.h

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/main.h`
- Purpose: shared driver-level definitions for the IPWireless PCMCIA stack.
- Important symbols/configuration: branding/version macros, queue size constants `IPWIRELESS_TX_QUEUE_SIZE` and `IPWIRELESS_RX_QUEUE_SIZE`, and `struct ipw_dev`, which binds together PCMCIA state, mapped memory, hardware context, network context, TTY context, and reboot work item.
- Dependencies: pulls in PCMCIA types and `hardware.h`; forward-declares `ipw_network` and `ipw_tty`.
- Integration role: this is the cross-file state carrier used by `main.c` and indirectly by sublayers needing global module params.
- Risks: queue-size constants are globally visible policy knobs; changes affect TTY/network buffering assumptions elsewhere. `IPWIRELESS_STATE_DEBUG` is enabled unconditionally in the header, so compile-time debug behavior may be broader than expected.
- Study notes: `struct ipw_dev` is the anchor object to keep in mind while reading the rest of the IPWireless sources.
