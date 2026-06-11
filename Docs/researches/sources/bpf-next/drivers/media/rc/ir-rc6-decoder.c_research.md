# Research: sources/bpf-next/drivers/media/rc/ir-rc6-decoder.c

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/ir-rc6-decoder.c`
- Raw decoder/encoder for RC6-0 and RC6-6A variants, including RC6_MCE.
- `ir_rc6_decode()` parses a common prefix, a doubled trailer/toggle bit, then length-based body payloads; for 32-bit 6A frames it recognizes MCE/Zotac/Kathrein customer codes and strips the MCE toggle bit from the reported scancode.
- Depends on rc-core Manchester helpers and uses multiple timing templates to model prefix, doubled toggle, and payload sections.
- Study note: variant detection is layered: mode comes from the header, then final protocol identity comes from payload length and, for 32-bit 6A, the customer-code prefix.
