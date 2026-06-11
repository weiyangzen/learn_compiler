# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/sve.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/sve.json`
This file provides SVE-focused speculative counters for Neoverse V3. Key symbols are `SVE_INST_SPEC`, predicate-state counters (`SVE_PRED_EMPTY_SPEC`, `SVE_PRED_FULL_SPEC`, `SVE_PRED_PARTIAL_SPEC`), first-fault load counters, and mixed SIMD/SVE integer-width counters such as `ASE_SVE_INT8_SPEC`. It integrates into the SVE-effectiveness and arithmetic-mix metrics, and the main risk is taxonomy overlap: some events are SVE-only, while others explicitly merge Advanced SIMD and SVE.
