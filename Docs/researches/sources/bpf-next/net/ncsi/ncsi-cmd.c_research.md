# Research: sources/bpf-next/net/ncsi/ncsi-cmd.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-cmd.c`
- Purpose: construct and transmit NCSI command packets, including standard commands and OEM/netlink-driven payloads.
- Important symbols: checksum/header builders (`ncsi_calculate_checksum`, `ncsi_cmd_build_header`), per-command emitters (`ncsi_cmd_handler_*`), dispatch table `ncsi_cmd_handlers`, request allocator `ncsi_alloc_command`, top-level sender `ncsi_xmit_cmd`.
- Dependencies/config: uses packet layouts in `ncsi-pkt.h`, request allocation/free in `ncsi-manage.c`, Ethernet framing helpers, `dev_queue_xmit`, and optional netlink metadata tracking.
- Integration role: common transmit path for probe/config/suspend workqueue logic, timer-driven monitor polls, OEM commands, and user-triggered netlink send-command requests.
- Risks: command correctness depends on exact payload sizing/alignment and checksum placement; OEM handling is especially sensitive because `nca->payload` may be caller-specified and copied via `unsafe_memcpy` under the assumption that skb sizing was already correct.
- Study notes: the handler table doubles as the protocol “ABI map” for fixed payload sizes; negative payload entries mean caller-managed variable-length commands.
