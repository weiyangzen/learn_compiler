# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.h

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.h`
- Purpose: inline helpers and declarations for building/parsing QLINK TLVs and converting structures.
- Important symbols: `qtnf_cmd_skb_put_buffer`, `qtnf_cmd_skb_put_tlv_arr`, `qtnf_cmd_skb_put_tlv_u32`, iterator macro `qlink_for_each_tlv`, and validation macro `qlink_tlv_parsing_ok`.
- Dependencies: `sk_buff`, cfg80211, and QLINK ABI definitions.
- Integration role: low-level message assembly/parsing support used by command constructors and response/event decoders.
- Risks: `qtnf_cmd_skb_put_tlv_arr` rounds payload size up to `QLINK_ALIGN` but only copies `arr_len`, leaving padding bytes unspecified. TLV iteration trusts `len` fields plus caller-provided buffer bounds; malformed data still requires careful outer validation.
- Study notes: the iterator macro encodes the expected TLV packing rule: each TLV body is padded to 4-byte alignment, but `hdr->len` stores unpadded payload length.
