# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip09/sys/uncore-cpa.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/hisilicon/hip09/sys/uncore-cpa.json`
Defines Hip09 system-level CPA uncore events and two derived average-bandwidth metrics, using `ConfigCode`, `Compat`, and `Unit: hisi_sicl,cpa`. Key symbols are `cpa_cycles`, per-port read/write counters, 32B/64B read-size splits, and the `cpa_p{0,1}_avg_bw` formulas. Risks: the formulas assume cycle-based normalization without embedding wall-clock scaling, and mixed hex formatting (`0x3` vs `0x61`) is slightly inconsistent.
