# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/frontend.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/frontend.json`
Front-end definitions for Goldmont Plus: `BACLEARS.*`, wrong-predecode restrictions, `ICACHE.*`, and `MS_DECODED.MS_ENTRY`. These events integrate with fetch-stall and uop-delivery analysis from adjacent files; key study note is that the I-cache events explicitly say they count differently than Silvermont, so cross-microarchitecture comparisons are risky.
