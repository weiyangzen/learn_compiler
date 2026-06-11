# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/retired.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/retired.json`
This file defines architecturally retired/committed Neoverse V3 events, especially instruction and branch taxonomy. Key symbols include `INST_RETIRED`, `OP_RETIRED`, `BR_RETIRED`, `BR_MIS_PRED_RETIRED`, and the detailed branch prediction breakdown (`BR_IMMED_PRED_RETIRED`, `BR_RETURN_MIS_PRED_RETIRED`, etc.), which support many branch-effectiveness metrics. Its integration role is the retired-side ground truth against speculative counters; the main study note is that `OP_RETIRED` is micro-op based while most other entries are instruction/branch based, so mixes between them need careful normalization.
