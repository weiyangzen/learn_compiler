# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_tc.c

Source group: `group-002597-328aa1e361e3`
Grouped report: `Docs/researches/groups/group-002597-328aa1e361e3_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_tc.c`

- Purpose: TC flower parser helpers that translate flow dissector matches into VCAP rule keys.
- Important symbols: `struct vcap_tc_flower_parse_usage` is consumed through `st`; each handler adds keys via `vcap_rule_add_key_*` and marks `st->used_keys`. Covered match domains are Ethernet addresses, IPv4/IPv6 addresses, L4 ports, VLAN/CVLAN, TCP flags, ARP, and IP TOS.
- Dependencies: kernel flow dissector API (`flow_rule_match_*`), protocol helpers (`be16_to_cpu`, `be32_to_cpu`, `ipv6_addr_any`, `is_zero_ether_addr`), TC extack reporting, and VCAP client helpers from `vcap_api_client.h`.
- Integration role: these are reusable parsing building blocks for higher-level TC offload code. They convert parsed flower selectors into hardware-specific VCAP key enums like `VCAP_KF_L3_IP4_SIP`, `VCAP_KF_L4_DPORT`, and TCP flag bits.
- Risks: handlers assume the caller has already selected a compatible VCAP keyset; unsupported ARP SHA/THA masks hard-fail; CVLAN TPID handling only distinguishes `ETH_P_8021Q` vs default placement; `used_keys` bookkeeping matters for later validation and can diverge from actual key programming if a future edit forgets to set it.
- Study notes: `*_usage` means “consume a dissector key if present.” Error paths are uniform: add no more keys, set `extack`, return underlying error. ARP opcode translation is hardware-specific via `enum vcap_is2_arp_opcode`.
