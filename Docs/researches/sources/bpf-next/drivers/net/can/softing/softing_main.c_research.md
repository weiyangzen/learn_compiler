# Research: sources/bpf-next/drivers/net/can/softing/softing_main.c

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/softing_main.c`
- Main Softing runtime driver: boots/shuts down the card, allocates per-bus CAN netdevs, implements TX via DPRAM FIFO and echo tracking, drains RX/ACK/error events from DPRAM in threaded IRQ context, exposes sysfs for card/netdev attributes, and integrates with CAN restart/start-stop semantics.
- Risks/study notes: bus control is card-global, so opening/stopping one interface can tear down and rebuild the other; TX queueing is bounded by both card-wide and per-netdev pending counters; error-state mapping is firmware-protocol driven; sysfs `output` is writable only while the interface is down.
