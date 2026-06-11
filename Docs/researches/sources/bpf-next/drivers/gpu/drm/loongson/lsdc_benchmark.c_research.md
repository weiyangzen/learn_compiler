# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.c`
Purpose: debug/benchmark helper measuring CPU-side copy throughput between GTT and VRAM-backed BOs. Important symbols are the copy procedures, `lsdc_benchmark_copy()`, and `lsdc_show_benchmark_copy()`, which allocate pinned BOs, map them, perform repeated copies, and print MB/s. Risk: throughput divides by elapsed milliseconds and can divide by zero for very short runs; this is tooling/debug code, not display-path logic.
