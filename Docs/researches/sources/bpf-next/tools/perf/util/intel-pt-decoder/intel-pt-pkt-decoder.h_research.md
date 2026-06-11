# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.h`
- Purpose: packet decoder interface and Intel PT packet-format constants.
- Important symbols: `INTEL_PT_NEED_MORE_BYTES`, `INTEL_PT_BAD_PACKET`, `INTEL_PT_PSB_STR`, `INTEL_PT_PSB_LEN`, `INTEL_PT_PKT_MAX_SZ`, `INTEL_PT_VMX_NR_FLAG`, `enum intel_pt_pkt_type`, `struct intel_pt_pkt`, and `enum intel_pt_pkt_ctx`.
- Dependencies: standard integer types.
- Integration role: shared wire-format contract for packet parsing, higher-level decode logic, and logging.
- Risks: enum values and PSB constants are protocol-defining; callers must preserve `pkt_ctx` across packets for correct BIP decoding.
- Study notes: this header is the compact reference for PT packet taxonomy before diving into the parser or full decoder.
