# Research: sources/bpf-next/drivers/s390/net/qeth_l3_main.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l3_main.c`
- Purpose: implements the qeth layer-3 discipline: IP address registration/recovery, multicast RX-mode syncing, routing mode programming, IPA assist startup, special ARP ioctls, L3 TX header construction, notifier-driven IPv4/IPv6 address tracking, and online/offline lifecycle.
- Important symbols/configuration: exported `qeth_l3_discipline`; address-table helpers (`qeth_l3_add_ip()`, `qeth_l3_delete_ip()`, `qeth_l3_recover_ip()`); ARP query/modify code; `qeth_l3_fill_header()`/`qeth_l3_xmit()` for packet formatting; IP notifier registration in module init/exit.
- Dependencies: heavy use of `qeth_core` transport/helpers, Linux IPv4/IPv6/device notifier APIs, neighbour/dst lookup, VLAN helpers, and AF_IUCV support.
- Integration role: this is the L3 counterpart to `qeth_l2_main.c`, translating Linux address/routing state into qeth IPA commands and TX metadata.
- Risks: address bookkeeping is split across `ip_htable` and `rx_mode_addrs`; online/offline recovery depends on `disp_flag` conventions; ARP query parsing walks variable-length firmware payloads and is easy to get wrong; notifier paths mix synchronous IPv4 handling with queued IPv6 work.
- Study notes: IP takeover (`ipato`) is software-side tagging that changes the flags sent in later SETIP commands; `sniffer`, CQ/HSUID, and IQD-specific behavior materially change what packets and assists are allowed.
