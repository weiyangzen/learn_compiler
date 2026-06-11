# Research: sources/bpf-next/net/ipv4/netfilter/nf_nat_snmp_basic_main.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_nat_snmp_basic_main.c`
- Purpose: basic SNMP ALG for NATed IPv4 networks. It scans ASN.1/BER SNMP payloads and rewrites embedded IPv4 addresses so application-level addresses match static NAT.
- Important symbols: `struct snmp_ctx` carries translation state and UDP checksum pointer; `fast_csum()` incrementally repairs UDP checksum when a 4-byte address is changed; `snmp_version()` accepts only SNMPv1/v2; `snmp_helper()` rewrites a BER-decoded IPv4 field from `ctx.from` to `ctx.to`; `snmp_translate()` runs the ASN.1 decoder; `help()` is the conntrack helper entry.
- Dependencies/configuration: depends on generated ASN.1 decoder definitions from `"nf_nat_snmp_basic.asn1.h"`, conntrack helper registration, UDP/IP header access, and NAT hook export via `nf_nat_snmp_hook`. `snmp_trap_helper` binds to UDP dst `162` (`snmp_trap` helper).
- Integration role: invoked for SNMP replies and originating traps on NATed flows; it does not create expectations, only payload rewriting guarded by UDP length validation and `skb_ensure_writable`.
- Risks: only SNMPv1/v2 supported; parser failure drops the packet; global `snmp_lock` serializes translation work; checksum adjustment is tightly coupled to 4-byte aligned/unaligned address replacement logic.
- Study notes: the actual BER traversal is external; this file’s logic is mostly policy around when to translate and how to update checksum cheaply after in-place address replacement.
