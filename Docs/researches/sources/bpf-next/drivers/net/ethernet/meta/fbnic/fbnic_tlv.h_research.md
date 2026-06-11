# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.h

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_tlv.h`
- Purpose: TLV wire-format definitions, parser metadata types, helpers/macros, and test message IDs.
- Important symbols/config: `struct fbnic_tlv_hdr` bitfield layout, `FBNIC_TLV_MSG_ALIGN/SIZE`, `enum fbnic_tlv_type`, `struct fbnic_tlv_index`, `struct fbnic_tlv_parser`, builder/getter prototypes, and convenience macros like `fbnic_tlv_attr_put_int` / `fta_get_uint`.
- Dependencies/integration: used by TLV builder/parser code and likely by firmware mailbox code outside this subset; includes endian-sensitive bitfield handling.
- Risks/study notes: bitfield layout depends on `__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD`, so ABI assumptions are explicit. `FBNIC_TLV_RESULTS_MAX` bounds parser result arrays globally.
