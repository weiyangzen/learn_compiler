# Research: sources/bpf-next/net/dsa/tag_brcm.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_brcm.c`
Purpose: Broadcom-family DSA tagger supporting multiple incompatible Broadcom wire formats: normal 4-byte in-frame tag, legacy 6-byte tag, legacy+FCS variant, and prepend variant.

Important symbols/configuration: `BRCM_TAG_LEN`, `BRCM_LEG_TAG_LEN`, ingress/egress opcode and reason-code bit definitions. `brcm_tag_xmit_ll()` and `brcm_tag_rcv_ll()` are shared helpers for 4-byte formats; legacy RX/TX paths handle 6-byte format and optional appended FCS regeneration via `crc32_le()`. Build-time inclusion is heavily gated by `CONFIG_NET_DSA_TAG_BRCM*`.

Dependencies/integration: depends on DSA etype-header helpers (`dsa_alloc_etype_header`, `dsa_strip_etype_header`, `dsa_etype_header_pos_rx`), queue mapping helpers, VLAN header inspection, and `dsa_conduit_find_user()`. Multiple `dsa_device_ops` instances are aggregated into `module_dsa_tag_drivers()`.

Risks: many subtly different layouts share code paths, so offset handling is error-prone; receive validation drops reserved reason codes and unexpected opcodes; the legacy RX path strips an internal VID 0 tag specially, which is hardware-specific policy. Padding/FCS handling matters because switch minimum-length checks happen after tag stripping.

Study notes: this is a good example of one source file hosting a protocol family under Kconfig control.
