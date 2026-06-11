# Research: sources/bpf-next/net/ncsi/ncsi-aen.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-aen.c`
- Purpose: parse and handle NCSI asynchronous event notifications (AEN), especially link-state changes and reconfiguration requests.
- Important symbols: validator `ncsi_validate_aen_pkt`; handlers `ncsi_aen_handler_lsc`, `ncsi_aen_handler_cr`, `ncsi_aen_handler_hncdsc`; dispatch table `ncsi_aen_handlers`; entrypoint `ncsi_aen_handler`.
- Dependencies/config: depends on packet structs from `ncsi-pkt.h`, device/channel lookup and reconfiguration helpers from `internal.h`, and netdev logging.
- Integration role: async side channel into the management state machine; AENs can reshuffle active channels, move channels back onto the config queue, or update cached link/HNC-driver status without waiting for polled commands.
- Risks: handler decisions depend on current channel/package multi-channel policy and list membership (`link` queue); races with monitor/config paths are possible if state transitions are not consistently locked.
- Study notes: `LSC` is the most behaviorally important path; it decides whether to fail over Tx, reset the device, or leave channels active purely for future AEN reception.
