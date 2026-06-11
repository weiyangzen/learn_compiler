# Research: sources/bpf-next/drivers/target/target_core_fabric_lib.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_fabric_lib.c`
- Purpose: transport-ID encode/decode helpers for persistent reservations across supported fabrics: SAS, FCP, SBP, SRP, and iSCSI.
- Important symbols: `target_get_pr_transport_id_len()`, `target_get_pr_transport_id()`, and `target_parse_pr_out_transport_id()` are the exported dispatchers; per-protocol helpers convert between `se_node_acl->initiatorname` text and SPC TransportID wire format.
- Dependencies/configuration: depends on `se_node_acl`, `se_portal_group->proto_id`, `t10_pr_registration`, SCSI protocol IDs, and kernel hex helpers (`hex2bin`, `bin2hex`, unaligned accessors).
- Integration role: PR code elsewhere can stay protocol-agnostic and call these helpers to serialize/parse initiator identifiers for reservation state exchange and validation.
- Risks: format assumptions are strict. SAS expects `naa.` prefix, FCP expects colon-separated hex WWPN text, SRP accepts optional `0x`, and iSCSI parsing mutates the input buffer in place by inserting `'\0'` at `",i,0x"`. Invalid formatting returns errors or false, so bad initiator naming will break PR interoperability.
- Study notes: most transports use fixed 24-byte IDs; iSCSI is the special case with variable length, 4-byte alignment, and optional ISID-based format-code `01b`. `iscsi_parse_pr_out_transport_id()` also lowercases hexadecimal ISID characters before comparison.
