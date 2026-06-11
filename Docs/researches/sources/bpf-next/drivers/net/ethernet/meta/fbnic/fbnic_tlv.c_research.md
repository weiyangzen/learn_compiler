# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.c`
- Purpose: generic page-backed TLV message builder/parser used for firmware messaging, plus a self-test message/parser pair.
- Important symbols/config: alloc/build helpers (`fbnic_tlv_msg_alloc`, `fbnic_tlv_attr_put_*`, nesting helpers), parse/validate helpers (`fbnic_tlv_attr_validate`, `fbnic_tlv_attr_parse`, `_parse_array`, `fbnic_tlv_msg_parse`), and the embedded `fbnic_tlv_test_*` round-trip test machinery.
- Dependencies/integration: relies on format definitions from `fbnic_tlv.h`; uses kernel page allocation, endian helpers, and random generation. No transport is shown here, only message construction/decoding.
- Risks/study notes: message header length is in dwords while attribute length is in bytes, and nested attributes temporarily store dword counts before close-out. That mixed-unit convention is easy to misuse when extending the format.
