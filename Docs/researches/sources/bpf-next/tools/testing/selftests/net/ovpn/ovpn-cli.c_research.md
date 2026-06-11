# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/ovpn-cli.c

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/ovpn-cli.c`
Purpose: C userspace control utility for the `ovpn` kernel interface, covering interface create/delete via RTNL, peer/key CRUD via generic netlink, TCP/UDP socket setup, multicast listener mode, and test-oriented TCP payload injection. Important symbols are `struct ovpn_ctx`, `struct nl_ctx`, the command enum/parser (`ovpn_parse_cmd`, `ovpn_parse_cmd_args`, `ovpn_run_cmd`), netlink helpers (`nl_ctx_alloc*`, `ovpn_nl_msg_send`, RTNL send/nest helpers), and domain logic such as `ovpn_new_peer`, `ovpn_new_key`, `ovpn_parse_key`, `ovpn_listen_mcast`, and `ovpn_waitbg`. Dependencies are `linux/ovpn.h`, libnl generic netlink, rtnetlink, mbedTLS base64 decoding, and standard sockets; integration role is the main binary exercised by the shell tests for namespace-local control of the kernel DCO implementation. Risks/study notes: command paths intentionally daemonize and keep sockets alive, so cleanup correctness matters; several file formats are parsed with fixed `fscanf` layouts, error reporting is stderr-heavy, and argument validation is mostly range-based rather than schema-based.
