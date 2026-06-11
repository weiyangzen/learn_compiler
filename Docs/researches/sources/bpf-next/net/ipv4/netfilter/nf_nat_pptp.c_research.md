# Research: sources/bpf-next/net/ipv4/netfilter/nf_nat_pptp.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_nat_pptp.c`
- Purpose: IPv4 Netfilter NAT helper glue for PPTP control/GRE flows. It rewrites PPTP call IDs in TCP control packets and aligns GRE expectations/NAT state so the data tunnel follows the translated control session.
- Important symbols: `pptp_nat_expected()` applies NAT setup to expected GRE related connections; `pptp_outbound_pkt()` rewrites outbound PNS-originated call IDs, notably deriving a translated call ID from the TCP reply tuple port; `pptp_exp_gre()` rewrites GRE expectation tuples/saved keys; `pptp_inbound_pkt()` rewrites peer call IDs on PAC->PNS control packets; `pptp_hooks` exports the helper vtable through `nf_nat_pptp_hook`.
- Dependencies/configuration: relies on conntrack/NAT helper infrastructure (`nf_nat_setup_info`, `nf_nat_mangle_tcp_packet`, expectation APIs, GRE/PPTP conntrack structs from `nf_conntrack_pptp.h` and `nf_conntrack_proto_gre.h`). Module lifecycle is just hook publication via RCU in `nf_nat_helper_pptp_init/fini`.
- Integration role: sits behind the PPTP conntrack helper and is called for control-plane parsing and GRE expectation creation; the NAT core and conntrack helper share state through `nf_conn_nat`, `nf_ct_pptp_master`, and `nf_nat_pptp`.
- Risks: explicitly documented limitation that multiple calls inside one control session break because translated call ID is borrowed from TCP source port; uses `BUG_ON(ct->status & IPS_NAT_DONE_MASK)` in expectation path; packet mangling failure drops traffic.
- Study notes: follow the two IDs carefully: original/master `pns_call_id` and `pac_call_id` versus translated values stored in `nat_pptp_info`. The direction handling in tuple construction is the key to understanding why both expected GRE directions are rewritten.
