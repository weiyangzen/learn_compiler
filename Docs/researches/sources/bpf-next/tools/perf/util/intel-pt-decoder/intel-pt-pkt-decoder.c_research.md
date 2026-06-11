# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.c

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.c`
- Purpose: raw Intel PT packet parser and pretty-printer.
- Important symbols: `intel_pt_get_packet()`, `intel_pt_upd_pkt_ctx()`, `intel_pt_pkt_desc()`, and many packet-specific helpers (`intel_pt_get_tma`, `intel_pt_get_ip`, `intel_pt_get_ext`, etc.); `packet_name[]` maps enum values to strings.
- Dependencies: endian/unaligned helpers, packet definitions in the header.
- Integration role: converts byte streams into `struct intel_pt_pkt` records, including context-sensitive BIP decoding inside block packets and normalization of packet descriptions for logs.
- Risks: parser correctness is critical because the higher decoder trusts `type/count/payload`; `intel_pt_get_packet()` skips trailing zero padding up to 8 bytes, which is subtle but intentional; ext opcode handling must stay aligned with Intel PT packet encoding.
- Study notes: start with `intel_pt_do_get_packet()` dispatch logic, then `intel_pt_upd_pkt_ctx()` to understand why block-item context is threaded through callers.
