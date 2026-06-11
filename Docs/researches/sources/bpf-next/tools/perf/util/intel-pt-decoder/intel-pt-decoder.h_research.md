# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-decoder.h`
- Purpose: public API and data-model header for the Intel PT decoder.
- Important symbols: sample flags (`INTEL_PT_IN_TX`, `INTEL_PT_SAMPLE_IPC`, etc.), `enum intel_pt_sample_type`, period/error enums, block-type metadata, `struct intel_pt_blk_items`, `struct intel_pt_vmcs_info`, `struct intel_pt_evd`, `struct intel_pt_state`, `struct intel_pt_buffer`, and `struct intel_pt_params`.
- Dependencies: `rbtree.h`, instruction decoder types, fixed-width integers.
- Integration role: defines the callback contract the embedding layer must implement (`get_trace`, `walk_insn`, `lookahead`, `findnew_vmcs_info`) and the state record returned by `intel_pt_decode()`.
- Risks: layout is large and semantically dense; some fields are dual-use or only meaningful under certain packet types; bitmask-driven block-item representation is compact but easy to misuse.
- Study notes: this header is the best map of decoder outputs; study `intel_pt_state` before reading the `.c` file.
