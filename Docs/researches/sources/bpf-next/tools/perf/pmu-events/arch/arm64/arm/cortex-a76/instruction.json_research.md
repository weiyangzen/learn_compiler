# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/instruction.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/instruction.json`
Purpose: A76 instruction-side event catalog mixing retired and speculative operation classes. Key symbols include `INST_RETIRED`, `INST_SPEC`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, barriers (`ISB_SPEC`/`DSB_SPEC`/`DMB_SPEC`), loads/stores, exclusives, crypto, SIMD/FP, and PC-changing branches. Integration role is to back operation-mix and branch metrics; study risk is that retired and speculative counters live together, so consumers must not compare them without intent.
