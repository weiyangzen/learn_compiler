# Research: sources/bpf-next/drivers/s390/net/qeth_l3_sys.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l3_sys.c`
- Purpose: implements L3 sysfs controls for routing mode, sniffer mode, HSUID, IP takeover policy/lists, VIPA addresses, and RXIP addresses.
- Important symbols/configuration: `QETH_DEVICE_ATTR` macro standardizes device attrs; exported `qeth_l3_attr_groups[]` contains base, `ipa_takeover`, `vipa`, and `rxip` groups.
- Dependencies: delegates most real work to `qeth_l3_*` helpers and shared locking/state in `struct qeth_card`; uses kernel IP parsers `in4_pton()`/`in6_pton()`.
- Integration role: user-facing configuration API for the L3 discipline’s software-maintained routing/takeover/address state.
- Risks: several stores are offline-only (`sniffer`, `hsuid`, `ipato_enable`); `qeth_l3_parse_ipatoe()` mutates the passed buffer despite a `const char *` signature; parsing and deletion rely on exact textual address/mask matches.
- Study notes: VIPA and RXIP sysfs operations are thin wrappers around the common `qeth_l3_modify_rxip_vipa()` path, differing mainly by type and multicast validation.
