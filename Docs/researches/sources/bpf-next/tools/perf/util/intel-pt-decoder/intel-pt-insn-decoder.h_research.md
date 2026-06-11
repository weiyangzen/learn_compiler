# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.h`
- Purpose: public type/function declarations for the PT instruction decoder.
- Important symbols: `INTEL_PT_INSN_DESC_MAX`, `INTEL_PT_INSN_BUF_SZ`, enums for instruction op and branch kind, and `struct intel_pt_insn`.
- Dependencies: standard integer types.
- Integration role: shared contract between low-level instruction decoding, the PT decoder, logging, and BTS synthesis.
- Risks: header uses `bool` in `struct intel_pt_insn` but does not include `<stdbool.h>` directly, so correctness depends on transitive inclusion order.
- Study notes: compact header, but critical because `INTEL_PT_INSN_BUF_SZ` constrains several copy/logging paths.
