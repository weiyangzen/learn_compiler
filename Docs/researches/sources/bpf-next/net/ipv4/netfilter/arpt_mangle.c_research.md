# Research: sources/bpf-next/net/ipv4/netfilter/arpt_mangle.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter/arpt_mangle.c`
- Purpose: ARP target module that rewrites ARP payload fields.
- Important symbols: `target()` conditionally rewrites sender/target hardware and protocol addresses after `skb_ensure_writable()`; `checkentry()` validates flag mask and accepted terminal verdict (`NF_DROP`, `NF_ACCEPT`, `XT_CONTINUE`); `arpt_mangle_reg` registers the `"mangle"` target.
- Dependencies: `struct arpt_mangle` ABI, ARP header layout, device type checks for FireWire special-casing, xtables target registration.
- Integration role: optional target plugged into `arp_tables` rule evaluation, typically from `arptables` mangle rules.
- Risks: payload parsing trusts ARP header `ar_hln`/`ar_pln` after bounds checks; FireWire (`ARPHRD_IEEE1394`) deliberately blocks target-side target-address rewrites.
- Study notes: simple module; almost all behavior is byte-level packet surgery.
