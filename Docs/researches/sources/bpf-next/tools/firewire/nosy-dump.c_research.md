# Research: sources/bpf-next/tools/firewire/nosy-dump.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/firewire/nosy-dump.c`
- Purpose: main FireWire bus snoop/decoder tool for PCILynx “nosy” mode, supporting raw packet view, transaction reconstruction, and stats.
- Important symbols: CLI/options, `subaction_create()`, `link_transaction_lookup()`, `handle_request_packet()`, `handle_response_packet()`, `decode_link_packet()`, `print_packet()`, `print_stats()`.
- Dependencies/integration: depends on `nosy-user.h`, `nosy-dump.h`, `list.h`, `decode_fcp()`, `popt`, poll/termios/signal APIs, and the `/dev/nosy` ioctl interface.
- Risks/study notes: transaction tracking is stateful and assumes retry/ack patterns of IEEE-1394 transactions; comments note several “should”/error cases that are not enforced. Good study target for protocol reassembly and packet-field decoding from bit-packed link-layer formats.
