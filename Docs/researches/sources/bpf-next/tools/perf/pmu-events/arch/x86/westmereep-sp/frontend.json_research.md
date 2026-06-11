# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/frontend.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-sp/frontend.json`
Visible contents also match the DP frontend file exactly: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`. It depends only on basic programmable-counter encoding and provides a minimal decoder-focused event group for the SP variant. Integration is straightforward, but the narrow scope means it is mainly useful when correlated with pipeline/uop stall signals. As with the FP file, duplication across variants is the main maintenance risk.
